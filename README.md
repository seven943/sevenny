一、项目结构（可直接照建）
ai_content_mvp/
│── main.py
│── config.py
│── requirements.txt
│── output/
│── agents/
│    ├── topic_agent.py
│    ├── script_agent.py
│    ├── style_agent.py
│── utils/
│    ├── file_utils.py
📦 二、安装依赖

requirements.txt

openai>=1.0.0
python-dotenv

安装：

pip install -r requirements.txt
🔑 三、配置 API Key

创建 .env 文件：

OPENAI_API_KEY=你的key
⚙️ 四、config.py
import os
from dotenv import load_dotenv

load_dotenv()

OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
MODEL = "gpt-4o-mini"

# 用户画像（可以改）
PERSONA = {
    "platform": "抖音",
    "audience": "20-35岁想赚钱的人",
    "tone": "直接、刺激、反认知"
}
🧠 五、Agent 1：选题

agents/topic_agent.py

from openai import OpenAI
from config import OPENAI_API_KEY, MODEL, PERSONA

client = OpenAI(api_key=OPENAI_API_KEY)

def generate_topics(niche, num=5):
    prompt = f"""
你是爆款短视频选题专家。

平台：{PERSONA['platform']}
人群：{PERSONA['audience']}

围绕【{niche}】生成 {num} 个爆款选题：

要求：
- 强钩子（让人想点）
- 有争议/反认知
- 控制在20字内
- 返回列表
"""

    res = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}]
    )

    return res.choices[0].message.content.split("\n")
✍️ 六、Agent 2：脚本

agents/script_agent.py

from openai import OpenAI
from config import OPENAI_API_KEY, MODEL, PERSONA

client = OpenAI(api_key=OPENAI_API_KEY)

def generate_script(topic):
    prompt = f"""
你是短视频带货/涨粉专家。

目标人群：{PERSONA['audience']}
风格：{PERSONA['tone']}

根据选题写脚本：
{topic}

结构：
1. 开头3秒钩子（必须炸）
2. 内容（有信息密度）
3. 结尾引导评论/关注

控制在60秒
"""

    res = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}]
    )

    return res.choices[0].message.content
🔥 七、Agent 3：风格强化

agents/style_agent.py

from openai import OpenAI
from config import OPENAI_API_KEY, MODEL, PERSONA

client = OpenAI(api_key=OPENAI_API_KEY)

def optimize_script(script):
    prompt = f"""
优化下面脚本，让它更容易爆：

要求：
- 情绪更强
- 更口语化
- 增加停留点（反转/冲突）
- 加互动引导

原文：
{script}
"""

    res = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}]
    )

    return res.choices[0].message.content
💾 八、文件保存工具

utils/file_utils.py

import os
from datetime import datetime

def save_output(content, prefix="content"):
    if not os.path.exists("output"):
        os.makedirs("output")

    filename = f"output/{prefix}_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"

    with open(filename, "w", encoding="utf-8") as f:
        f.write(content)

    return filename
🧩 九、主流程（核心 MVP）

main.py

from agents.topic_agent import generate_topics
from agents.script_agent import generate_script
from agents.style_agent import optimize_script
from utils.file_utils import save_output


def run(niche="AI赚钱", batch_size=5):
    print("🚀 开始生成内容...\n")

    topics = generate_topics(niche, batch_size)

    all_results = ""

    for i, topic in enumerate(topics):
        if not topic.strip():
            continue

        print(f"\n====== 选题 {i+1} ======")
        print(topic)

        script = generate_script(topic)
        final_script = optimize_script(script)

        result = f"""
【选题】
{topic}

【脚本】
{final_script}

-----------------------------------
"""

        print(result)
        all_results += result

    file_path = save_output(all_results)

    print(f"\n✅ 已保存到文件: {file_path}")


if __name__ == "__main__":
    run(batch_size=5)
▶️ 十、运行
python main.py
