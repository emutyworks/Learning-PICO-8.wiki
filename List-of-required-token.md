Token Limit: 8192  
|Token|Command|
|---|---|
|0|-- comment|
|1|local a|
|2|local a,b|
|3|local a=b|
|5|local a=b*c|
|6|local a=b,c=d|
|1|a|
|3|a=b|
|3|a+=b|
|4|a.b=c|
|3|a={}|
|4|a={a}|
|5|a={a,b}|
|6|a={{a,b}}|
|5|a=b*c|
|5|a[b]=c|
|7|a[b]=c*d|
|3|function _a() end|
|2|a()|
|3|a(b)|
|4|function _a(b) end|
|6|for a=b,c do end|
|7|for a=b,c,d do end|
|8|for a,b in pairs(c) do end|
|8|if a<b then c=d end|