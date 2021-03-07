Token Limit: 8192  
|Token|Command|
|---|---|
|0|-- comment|
|1|local a|
|2|local a,b|
|3|local a=b|
|5|local a=b*2|
|6|local a=b,c=d|
|1|a|
|3|a=b|
|3|a+=1|
|3|a={}|
|4|a={a}|
|5|a={a,b}|
|6|a={{a,b}}|
|5|a=b*2|
|5|a[1]=1|
|7|a[1]=b*2|
|3|function _a() end|
|2|a()|
|3|a(x)|
|4|function _a(a) end|
|6|for i=1,9 do end|
|7|for i=1,9,1 do end|
|8|for k,v in pairs(l) do end|
|8|if a<=b then c=1 end|