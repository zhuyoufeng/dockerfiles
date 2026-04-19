docker build -t zhuyoufeng/eclipse-temurin-ffmpeg:25-jre-noble .

docker run --rm zhuyoufeng/eclipse-temurin-ffmpeg:25-jre-noble ffmpeg -version

docker push zhuyoufeng/eclipse-temurin-ffmpeg:25-jre-noble

