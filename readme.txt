本文件夹存放参赛作品全部源代码。

文件说明：
- Dukang-AnxiSense-source.zip：作品完整源代码压缩包（不含node_modules和__pycache__）。

使用方法：
1. 解压后进入目录
2. 安装后端依赖：pip install -r requirements.txt
3. 配置API Key：在 .env 文件中填入 DOUBAO_API_KEY（参考 .env.example）
4. 启动后端：python app.py（端口5000）
5. 进入 frontend 目录，启动前端：cd frontend && npm install && npx vite --host --port 3000
6. 访问 http://localhost:3000

默认测试账号：
- 学生：student / student123
- 咨询师：counselor / student123
- 管理员：admin / student123

注：处于安全考虑没有将APIKey打包 需要自主配置
如果未配置API Key，调用AI时会自动调用LocalFallbackLLM
