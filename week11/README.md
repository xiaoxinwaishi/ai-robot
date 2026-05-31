# Week 11：Docker 进阶与 GitHub Pages 网页部署

## 实验内容

本周学习 Docker 进阶命令，包括查看容器、保存镜像和查看镜像列表。同时学习如何使用 GitHub Pages 将作业仓库部署成网页。

---

## 1. Docker 进阶命令

查看正在运行的容器：

`docker ps`

查看所有容器：

`docker ps -a`

查看本地镜像：

`docker images`

保存容器为新镜像：

`docker commit -m "install opencv and pybullet" -a "student" 容器ID my-ros2-env:v1.0`

---

## 2. GitHub Pages 部署步骤

1. 打开 GitHub 作业仓库
2. 进入 Settings
3. 找到 Pages
4. Source 选择 Deploy from a branch
5. Branch 选择 main
6. Folder 选择 root
7. 保存后等待网页部署完成

---

## 3. 本周整理

本周我继续整理前面几周的作业目录，并准备将 `ai_robotics_record` 仓库上传到 GitHub，通过 GitHub Pages 展示课程作业。

---

## 实验截图

### Docker 镜像与容器查看

![Docker进阶命令](img/docker_advanced.png)

### GitHub Pages 准备

![GitHub Pages准备](img/github_pages_prepare.png)

---

## 总结

通过本周实验，我了解了 Docker 镜像保存和管理方法，也学习了 GitHub Pages 的基本部署流程，为后续在线提交课程作业做准备。
