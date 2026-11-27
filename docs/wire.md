# 数据契约

数量为股、价格与现金为分。定位按到期前有效额度承诺；借贷费ACT/365、年率feeBps、按实际交付后尚未确认返还数量计提，每日四舍五入到分。默认借券必须105%市值现金担保。制造股息按登记日借贷链逐层形成等额应收应付。召回遵循先到期责任，替代来源不能比原召回期限晚交付。再次出借不得改变对原出借人的返还期限。拒付报告不是确认已返还。强制买入仅在缺口实际存在时安排，完成买入且到券才覆盖返券。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- locate：account, expires, id, source, units。
- short_fill：id, locate, settleDate, units。
- loan_delivery：loan, units。
- recall：deadline, id, source, units。
- replacement_offer：deliveryDate, source, units。
- dividend：amount, recordDate, security。
- buyin_fill：price, recall, units。
- return_confirm：source, units。
- day_close：date。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。
