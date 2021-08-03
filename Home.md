Welcome to the vue-dj-chart wiki!

# DjChartOption
djChart를 render 하기위해 `new DjChartOption(DjChartObject)`로 객체 생성 후 `vue-dj-chart`에 `:option` 으로 추가
## setData
chart render 이후 데이터를 변경하기위해 사용
```
const data = [{
   key: 'a', value: 22
   key: 'b', value: 67
   key: 'c', value: 15
   key: 'd', value: 45
}]
```