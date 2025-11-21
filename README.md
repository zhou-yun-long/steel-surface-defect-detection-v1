# Steel Surface Defect Detection

## 部署到GitHub Pages的步骤

1. 在GitHub上创建一个名为 `steel-surface-defect-detection` 的仓库
2. 将本地仓库与远程仓库关联：
   ```bash
   git remote add origin https://github.com/[your-username]/steel-surface-defect-detection.git
   git branch -M main
   git push -u origin main
   ```
3. 更新 `package.json` 中的 `homepage` 字段，将 `username` 替换为您的GitHub用户名
4. 运行部署命令：
   ```bash
   npm run deploy
   ```

## 项目依赖
- React
- TypeScript
- Vite
- gh-pages
