FROM busybox:latest@sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
COPY fake_module.sh /fake_module.sh
RUN chmod +x /fake_module.sh
ENTRYPOINT ["/fake_module.sh"]
