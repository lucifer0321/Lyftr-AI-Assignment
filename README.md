# Lyftr-AI-Assignment


Project Structure:

/app
  main.py
  storage.py
  models.py
  logging_utils.py
  metrics.py
  config.py
/tests
  test_webhook.py
  test_messages.py
  test_stats.py
Dockerfile
docker-compose.yml
Makefile
README.md

App/ Config.py:

import os

DATABASE_URL = os.getenv("DATABASE_URL")
WEBHOOK_SECRET = os.getenv("WEBHOOK_SECRET")
LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO")


App/Models.py:

import sqlite3, os
from app.config import DATABASE_URL

def init_db():
    path = DATABASE_URL.replace("sqlite:///", "")
    os.makedirs(os.path.dirname(path), exist_ok=True)
    conn = sqlite3.connect(path)
    conn.execute("""
    CREATE TABLE IF NOT EXISTS messages (
        message_id TEXT PRIMARY KEY,
        from_msisdn TEXT NOT NULL,
        to_msisdn TEXT NOT NULL,
        ts TEXT NOT NULL,
        text TEXT,
        created_at TEXT NOT NULL
    );
    """)
    conn.commit()
    conn.close()

App/storage.py:

import sqlite3, datetime
from app.config import DATABASE_URL

def conn():
    return sqlite3.connect(DATABASE_URL.replace("sqlite:///", ""), check_same_thread=False)

def insert_message(m):
    c = conn()
    try:
        c.execute("""INSERT INTO messages VALUES (?,?,?,?,?,?)""", (
            m["message_id"], m["from"], m["to"], m["ts"], m.get("text"),
            datetime.datetime.utcnow().isoformat()+"Z"
        ))
        c.commit()
        return True
    except sqlite3.IntegrityError:
        return False
    finally:
        c.close()

def list_messages(limit, offset, frm, since, q):
    db = conn()
    filters, params = [], []
    if frm:
        filters.append("from_msisdn=?"); params.append(frm)
    if since:
        filters.append("ts>=?"); params.append(since)
    if q:
        filters.append("LOWER(text) LIKE ?"); params.append(f"%{q.lower()}%")
    where = ("WHERE " + " AND ".join(filters)) if filters else ""
    rows = db.execute(f"SELECT * FROM messages {where} ORDER BY ts ASC, message_id ASC LIMIT ? OFFSET ?", params+[limit, offset]).fetchall()
    total = db.execute(f"SELECT COUNT(*) FROM messages {where}", params).fetchone()[0]
    db.close()
    return rows, total

def stats():
    db = conn()
    total = db.execute("SELECT COUNT(*) FROM messages").fetchone()[0]
    senders = db.execute("SELECT from_msisdn, COUNT(*) c FROM messages GROUP BY from_msisdn ORDER BY c DESC LIMIT 10").fetchall()
    first = db.execute("SELECT MIN(ts) FROM messages").fetchone()[0]
    last = db.execute("SELECT MAX(ts) FROM messages").fetchone()[0]
    db.close()
    return total, senders, first, last

App/loggings_utils.py:

import json, uuid, time, datetime, logging

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("api")

def log_request(**k):
    k["ts"] = datetime.datetime.utcnow().isoformat()+"Z"
    log.info(json.dumps(k))

App/metrics/.py:

from collections import defaultdict
http_counter = defaultdict(int)
webhook_counter = defaultdict(int)
latencies = []

def render():
    out=[]
    for (p,s),v in http_counter.items():
        out.append(f'http_requests_total{{path="{p}",status="{s}"}} {v}')
    for r,v in webhook_counter.items():
        out.append(f'webhook_requests_total{{result="{r}"}} {v}')
    return "\n".join(out)

App/ main.py:

from fastapi import FastAPI, Request, HTTPException
import hmac, hashlib, uuid, time, re
from app.models import init_db
from app.storage import insert_message, list_messages, stats
from app.logging_utils import log_request
from app.metrics import http_counter, webhook_counter, render
from app.config import WEBHOOK_SECRET

app = FastAPI()
init_db()

@app.middleware("http")
async def logger(req:Request, call_next):
    rid=str(uuid.uuid4())
    start=time.time()
    res=await call_next(req)
    latency=int((time.time()-start)*1000)
    http_counter[(req.url.path,str(res.status_code))]+=1
    log_request(level="INFO",request_id=rid,method=req.method,path=req.url.path,status=res.status_code,latency_ms=latency)
    return res

@app.get("/health/live")
def live(): return {"ok":True}

@app.get("/health/ready")
def ready():
    if not WEBHOOK_SECRET: raise HTTPException(503)
    return {"ok":True}

@app.post("/webhook")
async def webhook(req:Request):
    if not WEBHOOK_SECRET: raise HTTPException(503)
    body = await req.body()
    sig = req.headers.get("X-Signature")
    valid = hmac.new(WEBHOOK_SECRET.encode(), body, hashlib.sha256).hexdigest()
    if sig!=valid:
        webhook_counter["invalid_signature"]+=1
        raise HTTPException(401,{"detail":"invalid signature"})
    data = await req.json()
    if not re.match(r"^\+\d+$",data["from"]): raise HTTPException(422)
    ok = insert_message(data)
    webhook_counter["created" if ok else "duplicate"]+=1
    return {"status":"ok"}

@app.get("/messages")
def messages(limit:int=50, offset:int=0, from_:str=None, since:str=None, q:str=None):
    rows,total=list_messages(limit,offset,from_,since,q)
    return {"data":[{"message_id":r[0],"from":r[1],"to":r[2],"ts":r[3],"text":r[4]} for r in rows],
            "total":total,"limit":limit,"offset":offset}

@app.get("/stats")
def s():
    t,senders,f,l=stats()
    return {"total_messages":t,"senders_count":len(senders),
            "messages_per_sender":[{"from":x,"count":c} for x,c in senders],
            "first_message_ts":f,"last_message_ts":l}

@app.get("/metrics")
def m(): return render()


DockerFile:
FROM python:3.11-slim
WORKDIR /app
COPY app /app/app
RUN pip install fastapi uvicorn
CMD ["uvicorn","app.main:app","--host","0.0.0.0","--port","8000"]


