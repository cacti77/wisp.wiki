The Highcharts implementation attempts to closely follow the [Highcharts API](http://api.highcharts.com/highcharts). We make some concessions to support alternative default values, and to accommodate the differences between javascript and scala while preserving simplicity (such as 22-field case classes).

The current repl API supports the original series types from `3.0.6` and we are slowly updating to `4.0.4`. Methods are defined by plot type, and consume both data and functions: `area`, `areaspline`, `bar`, `column`, `line`, `pie`, `scatter`, `spline` By means of example:

    import com.quantifind.charts.repl.Highcharts._

    areaspline(0 until 6

![areaspline](https://github.com/quantifind/scala-highcharts/blob/master/images/areaspline.png)

    pie(0 until 6)

![pie](https://github.com/quantifind/scala-highcharts/blob/master/images/pie.png)

we are developing further support for more customized plots. For example, linear-regression:

    regression((0 until 100).map(x => -x + scala.util.Random.nextInt(25)))

![regression](https://github.com/quantifind/scala-highcharts/blob/master/images/regression.png)

