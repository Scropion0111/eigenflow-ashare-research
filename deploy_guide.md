# 🚀 A股推荐网站 - 5分钟上线指南

## ⚡ 最快部署方法（推荐）

### 步骤1：上传代码到GitHub
1. 去 https://github.com 新建仓库
2. 上传所有文件：
   - `app.py`
   - `today.json`
   - `history.csv`
   - `equity.csv`
   - `requirements.txt`

### 步骤2：一键部署
1. 去 https://share.streamlit.io
2. 连接你的GitHub账号
3. 选择仓库和 `app.py` 文件
4. 点击 "Deploy"

### 步骤3：获得网站链接
部署完成后，你会得到一个类似这样的链接：
`https://your-app-name.streamlit.app`

## 📱 本地测试方法

如果想先在本地看看效果：

```bash
# 1. 安装软件（如果失败就算了）
pip install streamlit pandas plotly

# 2. 运行网站
streamlit run app.py
```

然后浏览器会自动打开 `http://localhost:8501`

## 📊 网站功能

你的网站包含：
- 🥇 Top 3股票推荐
- 📈 TradingView专业图表
- 💰 历史资金曲线
- 💳 订阅支持（加二维码图片）

## 🔄 每天更新数据

每天运行这个命令更新推荐：
```bash
python a_share_web.py
```

然后重新部署到Streamlit Cloud。

## 💡 提示

- 网站完全免费
- 支持手机访问
- 可以分享链接给别人看

就这样，5分钟搞定！🎉

