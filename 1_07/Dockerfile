FROM ubuntu:24.04

RUN apt update && apt install -y curl

COPY script.sh /script.sh

RUN chmod +x /script.sh

CMD ["/script.sh"]