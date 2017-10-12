Renewal中需要添加两个字段

1. reason (String) 表示reject的原因
2. reviewCode (int) 表示需要manual review的原因
3. renewal中不需要有expiryDate，由reviewCode表示是否有extra extension

`GET /licenses`需要接受一个expiring参数，如`GET /licenses?expiring=true`，表示获取所有快要过期的license。具体多少天是快要过期可以自己定义。实际上只用了expiring=true的情况。这个要注意的是不要返回正在进行renew的license，renewal.status不是6且不是9就是正在进行中。

还要注意的是日期一定严格按照以下格式

1. expiryDate `DD/MM/YYYY`
2. issueDate `DD/MM/YYYY HH:MM:SS`
3. lastModified `DD/MM/YYYY HH:MM:SS`

json中的名字一定要是camelCase而不是snake case，即例如应该是`expiryDate`而不是`expiry_date`