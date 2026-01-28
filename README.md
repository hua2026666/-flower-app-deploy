# -flower-app-deploy
花与人查询系统 - 一键部署脚本
#!/bin/bash

# 一键部署花与人查询系统
# 使用方法：在服务器上执行 bash deploy.sh

set -e  # 遇到错误立即退出

echo "=========================================="
echo "  花与人查询系统 - 一键部署脚本"
echo "=========================================="

# 1. 更新系统
echo "📦 更新系统包..."
apt update && apt upgrade -y

# 2. 安装依赖
echo "🐍 安装 Python3 和 pip..."
apt install -y python3 python3-pip python3-venv nginx supervisor curl ufw

# 3. 创建项目目录
echo "📁 创建项目目录..."
mkdir -p /opt/flower_app
cd /opt/flower_app

# 4. 创建虚拟环境
echo "🐍 创建 Python 虚拟环境..."
python3 -m venv venv
source venv/bin/activate

# 5. 安装 Python 依赖
echo "📦 安装 Python 依赖..."
pip install --upgrade pip
pip install streamlit pandas tcb-py

# 6. 创建应用代码
echo "📝 创建应用代码..."
cat > app_enhanced.py << 'ENDOFFILE'
import streamlit as st
import pandas as pd
import uuid
import hashlib
from tcb import Tcb
from datetime import datetime
import time

# ==== 腾讯云开发配置 ====
# 请修改以下配置为你的实际值
ENV_ID = "your-env-id"  # 替换为你的环境ID
SECRET_ID = "your-secret-id"  # 替换为你的 SecretId
SECRET_KEY = "your-secret-key"  # 替换为你的 SecretKey

tcb = Tcb(SECRET_ID, SECRET_KEY, ENV_ID)
db = tcb.database()

COL_FLOWERS = "flowers"
COL_USERS = "users"
COL_LOGS = "logs"

# ==== 用户管理 ====
def get_user(username):
    res = db.collection(COL_USERS).where({"username": username}).get()
    if res.get("data"):
        return res["data"][0]
    else:
        # 新用户，默认普通用户
        user_id = str(uuid.uuid4())
        db.collection(COL_USERS).add({
            "username": username,
            "role": "user",
            "lastActive": datetime.now()
        })
        return {"username": username, "role": "user"}

def is_admin(user):
    return user.get("role") == "admin"

# ==== 数据操作 ====
def get_all_flowers():
    res = db.collection(COL_FLOWERS).orderBy("updatedAt", "desc").get()
    return pd.DataFrame(res.get("data", []))

def add_flower(flower, owner, creator):
    now = datetime.now()
    doc = {
        "flower": flower,
        "owner": owner,
        "creator": creator,
        "createdAt": now,
        "updatedAt": now
    }
    db.collection(COL_FLOWERS).add(doc)
    log_action("add", flower, creator)

def update_flower(_id, owner):
    db.collection(COL_FLOWERS).doc(_id).update({
        "owner": owner,
        "updatedAt": datetime.now()
    })
    log_action("update", _id, st.session_state.user["username"])

def delete_flower(_id):
    flower_info = db.collection(COL_FLOWERS).doc(_id).get()
    if flower_info.get("data"):
        flower_name = flower_info["data"]["flower"]
        db.collection(COL_FLOWERS).doc(_id).remove()
        log_action("delete", flower_name, st.session_state.user["username"])

def log_action(action, target, by):
    db.collection(COL_LOGS).add({
        "action": action,
        "target": target,
        "by": by,
        "timestamp": datetime.now()
    })

# ==== 主程序 ====
st.set_page_config(page_title="花与人查询系统", page_icon="🌸", layout="wide")
st.title("🌸 花与人查询系统（实时协作增强版）")

# 用户昵称
if "user" not in st.session_state:
    username = st.text_input("请输入昵称", value=f"用户{uuid.uuid4().hex[:6]}")
    if username:
        st.session_state.user = get_user(username)
        st.experimental_rerun()

if "user" in st.session_state:
    user = st.session_state.user
    st.write(f"👤 当前用户：**{user['username']}** ({user['role']})")

    # 加载数据
    df = get_all_flowers()
    if not df.empty:
        df["_id"] = df["_id"].astype(str)
        df_display = df[["flower", "owner"]].copy()
        df_display["owner"] = df_display["owner"].apply(lambda x: ", ".join(x) if isinstance(x, list) else "")
    else:
        df_display = pd.DataFrame(columns=["flower", "owner"])

    # 可编辑表格（自动同步）
    st.subheader("🌼 花与拥有者（实时编辑）")
    edited_df = st.data_editor(
        df_display,
        num_rows="dynamic",
        key=f"editor_{int(time.time())}"
    )

    # 自动保存逻辑
    if edited_df is not None:
        current_ids = set(df["_id"]) if not df.empty else set()
        edited_ids = set(edited_df.index.map(str)) if "_id" in edited_df.columns else set()
        
        # 处理新增和修改
        for idx, row in edited_df.iterrows():
            flower_name = row["flower"]
            owner_list = [o.strip() for o in row["owner"].split(",") if o.strip()] if pd.notna(row["owner"]) else []
            if not flower_name:
                continue
            
            if str(idx) in current_ids:
                # 修改
                if not df[df["_id"] == str(idx)].iloc[0]["owner"] == owner_list:
                    update_flower(str(idx), owner_list)
            else:
                # 新增
                add_flower(flower_name, owner_list, user["username"])
        
        # 处理删除
        for _id in current_ids - edited_ids:
            if is_admin(user) or df[df["_id"] == _id].iloc[0]["creator"] == user["username"]:
                delete_flower(_id)
            else:
                st.warning("⚠️ 你没有权限删除此花")
        
        time.sleep(1)  # 避免过于频繁请求
        st.experimental_rerun()

    # 查询
    st.subheader("🔍 查询")
    query_type = st.radio("方式", ["按人名查花", "按花名查人"], horizontal=True)
    if query_type == "按人名查花":
        all_owners = set(o for owners in df["owner"] for o in owners) if not df.empty else set()
        person = st.selectbox("人名", list(all_owners))
        if person:
            res = df[df["owner"].apply(lambda x: person in x if isinstance(x, list) else False)]
            st.write(f"**{person}** 拥有的花：", res["flower"].tolist())
    else:
        flower = st.selectbox("花名", df["flower"].tolist() if not df.empty else [])
        if flower:
            owners = df[df["flower"] == flower].iloc[0]["owner"]
            st.write(f"拥有 **{flower}** 的人：", owners)

    # 操作日志
    st.subheader("📜 最近操作")
    logs = db.collection(COL_LOGS).orderBy("timestamp", "desc").limit(10).get()
    for log in logs.get("data", []):
        st.write(f"**{log['by']}** {log['action']} **{log['target']}** 于 {log['timestamp']}")

    # 导出
    st.subheader("📤 导出")
    if not df.empty:
        csv = df[["flower", "owner"]].to_csv(index=False, encoding="utf-8-sig")
        st.download_button("下载 CSV", csv, "flowers_live.csv", "text/csv")
ENDOFFILE

# 7. 创建 requirements.txt
echo "📄 创建 requirements.txt..."
cat > requirements.txt << EOF
streamlit>=1.28.0
pandas>=1.5.0
tcb-py>=0.1.0
EOF

# 8. 创建 Supervisor 配置
echo "⚙️  配置 Supervisor..."
cat > /etc/supervisor/conf.d/flower_app.conf << EOF
[program:flower_app]
command=/opt/flower_app/venv/bin/streamlit run /opt/flower_app/app_enhanced.py --server.port 8501 --server.address 0.0.0.0
directory=/opt/flower_app
autostart=true
autorestart=true
stderr_logfile=/var/log/flower_app.err.log
stdout_logfile=/var/log/flower_app.out.log
user=root
environment=PYTHONPATH="/opt/flower_app"
EOF

# 9. 创建 Nginx 配置
echo "🌐 配置 Nginx..."
cat > /etc/nginx/sites-available/flower_app << 'EOF'
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8501;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP$remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto$scheme;
    }

    location /static {
        proxy_pass http://127.0.0.1:8501/static;
    }
}
EOF

# 10. 启用 Nginx 站点
ln -sf /etc/nginx/sites-available/flower_app /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default

# 11. 测试 Nginx 配置
nginx -t

# 12. 启动服务
echo "🚀 启动服务..."
systemctl enable supervisor
systemctl enable nginx
systemctl restart supervisor
systemctl restart nginx

# 13. 开放防火墙端口
echo "🔥 配置防火墙..."
ufw allow 22
ufw allow 80
ufw allow 443
ufw allow 8501
echo "y" | ufw enable || true

# 14. 创建管理脚本
echo "🛠️  创建管理脚本..."
cat > /opt/flower_app/manage.sh << 'EOF'
#!/bin/bash
case "$1" in
    start)
        supervisorctl start flower_app
        echo "应用已启动"
        ;;
    stop)
        supervisorctl stop flower_app
        echo "应用已停止"
        ;;
    restart)
        supervisorctl restart flower_app
        echo "应用已重启"
        ;;
    status)
        supervisorctl status flower_app
        ;;
    logs)
        tail -f /var/log/flower_app.out.log
        ;;
    update)
        cd /opt/flower_app
        source venv/bin/activate
        pip install -r requirements.txt
        supervisorctl restart flower_app
        echo "应用已更新并重启"
        ;;
    *)
        echo "用法:$0 {start|stop|restart|status|logs|update}"
        exit 1
esac
EOF

chmod +x /opt/flower_app/manage.sh

# 15. 创建环境配置模板
echo "⚙️  创建环境配置模板..."
cat > /opt/flower_app/.env.example << 'EOF'
# 腾讯云开发配置
ENV_ID=your-env-id
SECRET_ID=your-secret-id
SECRET_KEY=your-secret-key
EOF

# 16. 设置权限
chown -R root:root /opt/flower_app
chmod -R 755 /opt/flower_app

echo ""
echo "=========================================="
echo "✅ 部署完成！"
echo "=========================================="
echo ""
echo "📋 接下来需要做的操作："
echo "1. 编辑环境配置："
echo "   nano /opt/flower_app/.env"
echo "   （复制 .env.example 的内容并填写你的腾讯云开发信息）"
echo ""
echo "2. 重启应用使配置生效："
echo "   /opt/flower_app/manage.sh restart"
echo ""
echo "3. 配置域名和 HTTPS："
echo "   sudo certbot --nginx"
echo ""
echo "🌐 访问地址："
echo "   http://$(curl -s ifconfig.me)"
echo ""
echo "🛠️  管理命令："
echo "   /opt/flower_app/manage.sh {start|stop|restart|status|logs|update}"
echo ""
echo "📁 项目路径：/opt/flower_app"
echo "=========================================="
