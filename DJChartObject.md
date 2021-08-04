# DJChartObject
**data**: Array<{key: any, value: any}>; // render를 위한 데이터

**type**: [WiseChartType](https://github.com/odj0220/vue-dj-chart/wiki/DJChartObject/_edit#enum-wisecharttype); // chart 타입

**dcChart**: string; // type이 DC_CHART 일때 render 할 dc 차트 타입

**legends**: { [key: string]: string; }; 

**colors**: { [key: string]: string; };

**slicesCap**: number; // pieChart 일때 지정된 숫자보다 큰 조각들은 하나의 조각으로 합쳐짐

**slicesPercent**: number; // pieChart 일때 설정 숫자보다 큰 비율일때만 레전드 표기

**radius**: number; // pieChart 일때 동작하며 설정하지 않으면 width, height를 기준으로 자동으로 설정되고 설정시 반지름으로 차트가 생성

**externalLabels**: number; // pieChart 일때 차트 외부로 표기되는 레이블의 반경

**innerRadius**: number; // pieChart 일때 도넛모양의 차트를 만들경우 사용

**seriesTypes**: { [key: string]: string; }; // composite 타입일때 key별 타입 설정 "line", "symbol", "bar", "stepLine", "lineSymbol" , "smoothLine"

**seriesOptions**:  
````
{
  [key: string]: {
     renderArea: boolean; // default: false
     smooth: boolean; // default: false
     lineWidth: number; // default: 1.5, 선 굵기
     dashStyle: string; // default: null
     /*
     * (선, 공백) repeat
     * (5, 3, 2, 3) 이런식으로 가능
     */
  };
};
````
**yAxisOptions**: Array<[YAxisOption](https://github.com/odj0220/vue-dj-chart/wiki/DJChartObject/_edit#yaxisoption-extends-basicaxisoption)>;

**yAxisLabel**: string; // 왼쪽 Y축 레이블

**xAxisOption**: [XAxisOption](https://github.com/odj0220/vue-dj-chart/wiki/DJChartObject/_edit#xaxisoption-extends-basicaxisoption); 

**xAxisLabel**: string; // X축 레이블

**onClick**: (data: any, event: any) => void;

**onFilterChanged**: (chart: any) => void;

**onClickEvent**; (data: any) => void;

**dimension**; // data를 사용하지 않고 crossfilter 사용시

**group**; // data를 사용하지 않고 crossfilter 사용시

**tooltip**: (data: any) => `html tag` or `string`;

**highlight**: 
```
Array<{
  domain: Array<any>; // [min, max]
  color: string; // default: blue
  label: string; // default: '',  highlight label
  opacity: number; // (0~1, default: .3): 투명도
}>;
```
**elasticLeftMargin**: boolean = true;

**elasticRightMargin**: boolean = true;

**margins**: 
```
{
  top: 10,
  right: 50,
  bottom: 30,
  left: 30
}
```

# Interface

### `enum` WiseChartType 
```
{
  PIE_CHART = 'pieChart',
  CLOUD_CHART = 'cloudChart',
  COMPOSITE = 'composite',
  HEATMAP = 'heatmap',
  DC_CHART = 'dcChart',
  STACKED_BAR = 'stackedBar'
}
```

### `enum` AxisOptionType
```
{
  DATE = 'date', // x축이 date 타입일때 지정
  LINEAR = 'linear', // x축이 number 속성으로 range 표기가 필요할때 지정, domain 옵션 필요
  ORDINAL = 'ordinal' // x축을 있는 그대로 표기할때 사용
}
```

### BasicAxisOption
```
{
  axisLabel: string; // x축에 표기될 label 설정
  domain: Array<number>; // 제외 가능하며 제외시 value 의 min, max
  prevTickText: string; // tick의 앞쪽에 나타날 문자를 지정 tickFormat 지정시 tickFormat 우선
  nextTickText: string; // tick의 뒤쪽에 나타날 문자를 지정 tickFormat 지정시 tickFormat 우선
  tickFormat: (value: any, index?: any, size?: any) => string; // tick 표기를 변경하고 싶을때 사용 해당옵션 적용시 최우선으로 적용
  ticks: number; // x축에 몇개의 tick을 표기할지 설정
}
```

### XAxisOption `extends` [BasicAxisOption](https://github.com/odj0220/vue-dj-chart/wiki/DJChartObject#basicaxisoption)
```
{
  type: AxisOptionType;
  dateFormat: string; // type이 date 일때 필요 하며 data의 date format 형식 ex) YYYYMMDD
  dateTickFormat: string; // type이 date 일때 필요 chart의 x축에 표기될 형식
}
```

### YAxisOption `extends` [BasicAxisOption](https://github.com/odj0220/vue-dj-chart/wiki/DJChartObject#basicaxisoption)
```
{
  keys: Array<string>; // data의 key를 group 하여 축에 표기 ["itemLarge/top", "itemLarge/bottom", "itemLarge/sportswear"]
  size: number; // seriesType 에 symbole이 포함되어 있을때 symbole의 크기
  divideFactor: number;
}
```