name: Weekly V2Ray Nodes Email

on:
  schedule:
    - cron: '0 4 * * 1'  # 周一 北京时间12点 (UTC 4点)
  workflow_dispatch:     # 手动触发测试

jobs:
  send-email:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch latest nodes
        run: |
          curl -s https://raw.githubusercontent.com/Pawdroid/Free-servers/main/sub -o nodes.txt
          echo "最新订阅: https://raw.githubusercontent.com/Pawdroid/Free-servers/main/sub" > email-body.txt
          echo "" >> email-body.txt
          echo "其他订阅:" >> email-body.txt
          echo "https://raw.githubusercontent.com/MatinGhanbari/v2ray-configs/main/subscriptions/v2ray/all_sub.txt" >> email-body.txt
          echo "节点更新时间：$(date)" >> email-body.txt

      - name: Send email
        uses: dawidd6/action-send-mail@v3
        with:
          server_address: smtp.163.com
          server_port: 465
          username: ${{ secrets.EMAIL_USER }}
          password: ${{ secrets.EMAIL_PASS }}
          subject: '每周免费 V2RayN 节点推送 - ${{ github.event.schedule || "手动触发" }}'
          to: yangrangquan@163.com
          from: GitHub Nodes <${{ secrets.EMAIL_USER }}@163.com>
          body: file://email-body.txt
          secure: true
