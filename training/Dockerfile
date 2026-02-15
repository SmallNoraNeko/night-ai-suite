FROM ubuntu:24.04
LABEL maintainer="Night"
# 這是訓練環境 (Training)
RUN apt-get update && apt-get install -y python3 git
# === 設定 Banner ===
COPY banner.txt /etc/banner.txt
# 讓每次進入時都顯示 banner內容
RUN echo 'cat /etc/banner.txt' >> /root/.bashrc
# 設定提示字元顏色 (紅色)
RUN echo 'export PS1="\[\e[1;31m\](Training) root@Night:\[\e[m\]\w# "' >> /root/.bashrc
CMD ["/bin/bash"]
