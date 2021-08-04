### WiseChartType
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

### AxisOptionType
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

### XAxisOption extends [BasicAxisOption](BasicAxisOption)