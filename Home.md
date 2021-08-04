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

## getKeys(): Array<string>
## getLegends(): {[key: string]: string}
## filterAll(): void
필터 초기화

