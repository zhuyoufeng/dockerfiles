FROM eclipse-temurin:25-jre-noble

# 设置非交互式环境变量，避免安装过程中的交互提示
ENV DEBIAN_FRONTEND=noninteractive

# 更新包列表并安装 FFmpeg
# 清理缓存以减小镜像体积
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ffmpeg && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# 验证 FFmpeg 安装
RUN ffmpeg -version

# 设置工作目录
WORKDIR /app

# 默认命令
CMD ["java", "-version"]
