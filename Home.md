Welcome to the vue-dj-chart wiki!

# DjChartOption
djChart를 render 하기위해 `new DjChartOption(`[DjChartObject](https://github.com/odj0220/vue-dj-chart/wiki/DjChartObject)`)`로 객체 생성 후 `vue-dj-chart`에 `:option` 으로 추가
````
const chartOption = new DjChartOption({...});
````

## setData(Array<{key:any, value:any}>): void
chart render 이후 데이터를 변경하기위해 사용
```
const data = [{
   key: 'a', value: 22
   key: 'b', value: 67
   key: 'c', value: 15
   key: 'd', value: 45
}]

chartOption.setData(data);
```

## setAxisOption(): Array<[AxisOption](https://github.com/odj0220/vue-dj-chart/wiki/AxisOption)>
vue-dj-chart 내부에서 DjChartObject를 이용하여 AxisOption을 생성할때 사용하는 함수
DjChartOption에 "data" 와 "yAxisOptions" 가 설정 되어 있을 경우만 정상 동작 가능
## getKeys(): Array<string>
현재 차트의 key 목록을 반환, "data" 가 set 되어 있을 경우만 정상 동작
## getLegends(): {[key: string]: string}
차트에 반영된 데이터를 이용하여 legend를 생성 할 수 있는 정보를 리턴
## filterAll(): void
필터 초기화

# Example
## [composite](https://github.com/odj0220/vue-dj-chart/wiki/composite)
## [pieChart](https://github.com/odj0220/vue-dj-chart/wiki/pieChart)
## [cloudChart](https://github.com/odj0220/vue-dj-chart/wiki/cloudChart)
## [dcChart](https://github.com/odj0220/vue-dj-chart/wiki/dcChart)
