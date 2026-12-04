# 雪板同程托运的长度复测与换车交接

## 现场口径

scale 的 spanMm 是合成长度，package 指包装身份；inventory 的 split 有实物子件。legs 给旅客乘坐段及车号，racks 给真实物理形式。cargo 的 loaded、unloaded、claimed 为不同确认，passes 给承诺是否允许异程。

tool 的板架容量按车的器材档案确认，换程后的同号架位单独解释。claimDesk 的 received 不是列车的到站消息。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 后续办理的合成资料

handoverPlans 记录拟承接的新程和最迟装车时点。deskEvents 供接续站确认待装和改乘。replays 分别承接同一组前序来件，旧车卸载以 g2 及 c1 确认。18 时 C 车长架只剩一格，B 车同号架位不兼容，D 车适合 p1 已安排的板。有同行要求的票未实际换程或拒绝异程时，不计作已送达。接续受领与最后实装是独立事实。

原先承诺的 p2 在 16 已送达旅客，接续 C 车上的 R9 有且仅有一格可用。17 尚无旧车 B2 的实卸，18 先确认实卸，再接收受理来件。p2 明确改为异程后才释放 R9，另办票的实装仍要现场确认。两条后续在同一前序下分别回放，改约确认不当作板件交还。

B 车 R7 的标签不能代替 C 实车上的长架。终到出站按每件 unload 与 claim 来件核对，拿到另一板不释放仍待后送的 B2。同程改为异程需要实际乘客确认。
