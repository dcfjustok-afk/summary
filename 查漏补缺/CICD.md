CI/CD
    持续集成（Continuous Integration）
    持续交付（Continuous Delivery）
    持续部署（Continuous Deployment）

⚙️ 1. CI/CD 是什么

CI（Continuous Integration）持续集成：自动化构建、测试、质量检查。
CD（Continuous Delivery/Deployment）持续交付/部署：代码自动发布上线。

🚀 2. 典型流程
开发 → push 代码 → CI 触发 → 构建打包 → 测试（单测/E2E） 
→ 上传构建产物到 CDN / OSS → 部署服务器 → 发布上线

🧱 3. 工具链举例

CI 平台：GitHub Actions、GitLab CI、Jenkins、CircleCI
构建：Vite、Webpack、Rollup
测试：Jest、Playwright、Cypress
部署：K8s、Docker、Nginx、OSS、Vercel


