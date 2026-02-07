# 🚀 GitHub一键部署指南

## 方法1：Streamlit Cloud（推荐，5分钟搞定）

### 步骤1：创建GitHub仓库
1. 去 https://github.com 新建仓库
2. 仓库名：`a-share-recommend`（随便取名）
3. **不要**勾选"Add a README file"
4. 创建仓库

### 步骤2：上传文件
在GitHub网页上：
1. 点击"uploading an existing file"
2. 把这些文件都上传：
   - `app.py`
   - `today.json`
   - `history.csv`
   - `equity.csv`
   - `requirements.txt`

### 步骤3：部署到Streamlit Cloud
1. 去 https://share.streamlit.io
2. 登录GitHub账号
3. 选择你的仓库 `a-share-recommend`
4. 选择文件 `app.py`
5. 点击"Deploy"

### 步骤4：获得网站链接
部署完成后，你会得到类似这样的链接：
```
https://your-app-name.streamlit.app
```

这个链接可以直接分享给别人访问！

## 方法2：本地运行（测试用）

如果想先在本地测试：

```bash
# 1. 安装依赖
pip install streamlit pandas plotly

# 2. 启动网站
streamlit run app.py
```

然后浏览器打开：http://localhost:8501

## 📝 日常更新

每天更新数据：
```bash
python a_share_web.py
```

然后把新的`today.json`、`history.csv`、`equity.csv`上传到GitHub，网站会自动更新。

## 💡 优势

- ✅ **免费** - Streamlit Cloud永久免费
- ✅ **无需服务器** - 云端托管
- ✅ **自动HTTPS** - 安全加密
- ✅ **全球访问** - 任何人都能访问
- ✅ **自动更新** - 上传新数据就更新

---

**现在就开始部署吧！** 🎉

