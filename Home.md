# Spark Plus

스파크 플러스 패키지는 주소체계 데이터베이스와 연동해 위치 정보의 데이터 분석을 위한 데이터프레임을 생성합니다.

## Get Started

1. 패키지 설치

```
$ pip install sparkplus
```

2. 주소체계 데이터베이스 연동

3. 패키지 import

```
from sparkplus import CoordDataFrame, RoadnameDataFrame

coord_df = CoordDataFrame(source_df)
roadname_df = RoadnameDataFrame(source_df)
```

## Usage

### SPDataFrame
주소체계 데이터베이스에서 필요한 광역시 테이블을 Spark DataFrame으로 불러옵니다.
```
table_df = SPDataFrame(ss, tablenames, driver, url, user, password)
table_df.select('roadname_code', 'sido', 'sigungu', 'eupmyeondong').show()
```

### CoordDataFrame
위치 좌표를 포함하는 데이터프레임에 pnu, h3, zipcode, emd, roadname, roadname_addr, jibun 등의 컬럼을 추가합니다.
```
df = CoordDataframe(source_df, gdf, table_df, x_colname, y_colname)
```

**coord_to_pnu()**
해당 위치 좌표에 매칭되는 PNU 코드 컬럼을 추가합니다.

**coord_to_h3()**
해당 위치 좌표에 매칭되는 h3 컬럼을 추가합니다.

**coord_to_zipcode()**
해당 위치 좌표에 매칭되는 우편번호 컬럼을 추가합니다.

**coord_to_emd()**
해당 위치 좌표에 매칭되는 법정동코드 컬럼을 추가합니다.

**coord_to_roadname()**
해당 위치 좌표에 매칭되는 도로명주소(시도, 시군구, 도로명, 읍면동, 법정리, 지하여부, 건물 본번, 건물 부번) 컬럼을 추가합니다.

**coord_to_roadname_addr()**
해당 위치 좌표에 매칭되는 전체 도로명주소 컬럼을 추가합니다.

**coord_to_jibun()**
해당 위치 좌표에 매칭되는 지번주소(시도, 시군구, 읍면동, 법정리, 산 여부, 지번 본번, 지번 부번) 컬럼을 추가합니다.

**join_with_table()**

### RoadnameDataFrame
```
df = RoadnameDataFrame()
```


