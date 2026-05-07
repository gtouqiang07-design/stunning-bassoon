# stunning-bassoon
so available
campus-agent/
│
├── backend/
│   ├── main.py
│   ├── agents/
│   │   ├── collector_agent.py
│   │   ├── classify_agent.py
│   │   ├── planner_agent.py
│   │   └── notify_agent.py
│   ├── database.py
│   ├── models.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── components/
│   │       └── NotificationCard.jsx
│   └── package.json
│
└── README.md
fastapi
uvicorn
sqlalchemy
python-dotenv
openai
pydantic
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./campus_agent.db"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}
)

SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)

Base = declarative_base()
from sqlalchemy import Column, Integer, String
from database import Base

class Notification(Base):
    __tablename__ = "notifications"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String)
    content = Column(String)
    category = Column(String)
    priority = Column(String)
    deadline = Column(String)
    class CollectorAgent:

    def collect(self):
        mock_data = [
            {
                "title": "高数作业截止提醒",
                "content": "高等数学第三章作业将在本周五晚上8点截止提交"
            },
            {
                "title": "奖学金申请通知",
                "content": "2026年度优秀学生奖学金申请开始，请于5月20日前提交材料"
            },
            {
                "title": "篮球比赛报名",
                "content": "校园篮球比赛开始报名，欢迎参加"
            }
        ]

        return mock_data

        from openai import OpenAI
import os
from dotenv import load_dotenv

load_dotenv()

client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

class ClassifyAgent:

    def classify(self, text):

        prompt = f"""
        你是一个校园信息分类 AI。

        请分析以下通知属于哪个类别：

        可选类别：
        - 作业
        - 考试
        - 奖学金
        - 活动
        - 社团
        - 其他

        内容：{text}

        只返回类别名称。
        """

        response = client.chat.completions.create(
            model="gpt-4.1-mini",
            messages=[
                {
                    "role": "user",
                    "content": prompt
                }
            ]
        )
        class PlannerAgent:

    def plan_priority(self, category):

        mapping = {
            "考试": "高",
            "作业": "高",
            "奖学金": "中",
            "活动": "低",
            "社团": "低"
        }

        return mapping.get(category, "普通")

        return response.choices[0].message.content
        class NotifyAgent:

    def notify(self, item):
        print("=" * 50)
        print(f"通知标题: {item['title']}")
        print(f"类别: {item['category']}")
        print(f"优先级: {item['priority']}")
        print("已推送给学生")
        print("=" * 50)
        from fastapi import FastAPI
from database import Base, engine, SessionLocal
from models import Notification

from agents.collector_agent import CollectorAgent
from agents.classify_agent import ClassifyAgent
from agents.planner_agent import PlannerAgent
from agents.notify_agent import NotifyAgent

Base.metadata.create_all(bind=engine)

app = FastAPI()

collector = CollectorAgent()
classifier = ClassifyAgent()
planner = PlannerAgent()
notifier = NotifyAgent()

@app.get("/")
def home():
    return {
        "message": "Campus AI Agent Running"
    }

@app.post("/run-agent")
def run_agent():

    db = SessionLocal()

    data = collector.collect()

    results = []

    for item in data:

        category = classifier.classify(item["content"])

        priority = planner.plan_priority(category)

        notification = Notification(
            title=item["title"],
            content=item["content"],
            category=category,
            priority=priority,
            deadline="待识别"
        )

        db.add(notification)
        db.commit()

        result = {
            "title": item["title"],
            "category": category,
            "priority": priority
        }

        notifier.notify(result)

        results.append(result)

    return {
        "status": "success",
        "results": results
    }

@app.get("/notifications")
def get_notifications():

    db = SessionLocal()

    data = db.query(Notification).all()

    return data
    OPENAI_API_KEY=你的APIKEY
    cd backend

pip install -r requirements.txt

uvicorn main:app --reload
http://127.0.0.1:8000/docs
{
  "name": "campus-agent-frontend",
  "version": "1.0.0",
  "dependencies": {
    "axios": "^1.6.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
export default function NotificationCard({ item }) {

  return (
    <div
      style={{
        border: '1px solid #ccc',
        padding: '15px',
        marginBottom: '10px',
        borderRadius: '10px'
      }}
    >
      <h3>{item.title}</h3>

      <p>类别: {item.category}</p>

      <p>优先级: {item.priority}</p>
    </div>
  )
}
import { useEffect, useState } from 'react'
import axios from 'axios'
import NotificationCard from './components/NotificationCard'

export default function App() {

  const [list, setList] = useState([])

  const fetchData = async () => {

    const res = await axios.get(
      'http://127.0.0.1:8000/notifications'
    )

    setList(res.data)
  }

  const runAgent = async () => {

    await axios.post(
      'http://127.0.0.1:8000/run-agent'
    )

    fetchData()
  }

  useEffect(() => {
    fetchData()
  }, [])

  return (
    <div style={{ padding: '30px' }}>

      <h1>AI 校园信息 Agent</h1>

      <button
        onClick={runAgent}
        style={{
          padding: '10px 20px',
          marginBottom: '20px'
        }}
      >
        运行 Agent
      </button>

      {
        list.map((item) => (
          <NotificationCard
            key={item.id}
            item={item}
          />
        ))
      }

    </div>
  )
}
cd frontend

npm install

npm run dev
