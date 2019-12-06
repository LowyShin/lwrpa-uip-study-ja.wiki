```vba
datetime.Parse("2019-11-30").AddDays(1).toString("yyyy-MM-dd")
2019-12-01

today.toString(“yyyy/MM/dd”)
2019/02/04

today.toString(“yy/M/d”)
19/2/4

now.toString(“yyyy/MM/dd HH:mm:ss”)
2019/02/04 20:30:05

now.toString(“yyyy/MM/dd hh:mm:ss”)
2019/12/04 08:30:05

today.AddDays(1).ToString(“yyyy/MM/dd”)
2019/12/05

today.AddDays(-1).ToString(“yyyy/MM/dd”)
2019/12/03

CDate(today.AddMonths(1).toString(“yyyy-MM-01”)).AddDays(-1).toString(“yyyy/MM/dd”)
2019/11/30

today.ToString(“ddd”)
Mon

today.ToString(“dddd”)
Monday

```

## Links

* VB Functions(ja)
  * http://rpa-navi.com/archives/897