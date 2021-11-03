# Spark Plus

스파크 플러스 패키지는 주소체계 데이터베이스와 연동해 위치 정보의 데이터 분석을 위한 데이터프레임을 생성합니다.

## 빠른 시작

### 1. sparkplus 설치

```
$ pip install sparkplus
```

### 2. 주소체계 데이터베이스 연동

[주소체계 데이터베이스 가이드 참고](https://github.com/SWM-SparkPlus/kr-address-db-updater/wiki)

[mysql-jdbc-driver 다운로드](https://www.lesstif.com/dbms/mysql-jdbc-driver-14090356.html)

```
import sparkplus.core import load_tables

table_df = load_tables(spark_session, table_names, driver="com.mysql.cj.jdbc.Driver", url={db_url}, user={db_user}, password={db_password})
```

### 3. import

```
from sparkplus.core import CoordDataFrame, RoadnameDataFrame, NumaddrDataFrame, load_tables

```

## Usage

### load_tables
주소체계 데이터베이스에서 필요한 광역시 테이블을 Spark DataFrame으로 불러옵니다.
```
table_df = load_tables(ss, tablenames, driver=driver, url=url, user=user, password=password)
table_df.select('roadname_code', 'sido', 'sigungu', 'eupmyeondong').show()
```

### CoordDataFrame
위치 좌표를 포함하는 데이터프레임을 주소체계 데이터베이스와 연동하여 pnu코드, h3, 우편번호, 법정동코드, 도로명주소(시도/시군구/읍면동/법정리/도로명/지하여부/건물 본번/건물 부번), 도로명주소(전체), 지번주소(시도/시군구/읍면동/법정리/지번 본번/지번 분번) 등의 컬럼을 추가합니다.

```
coord_df = CoordDataFrame(source_df)
```

### RoadnameDataFrame
비정형 도로명주소를 포함하는 데이터프레임을 주소체계 데이터베이스와 연동하여 분석 및 시각화할 수 있는 형태로 전처리한 컬럼을 추가합니다.

``` 
roadname_df = RoadnameDataFrame(source_df)
```

### NumaddrDataFrame
지번 주소를 포함하는 데이터프레임을 주소체계 데이터베이스와 연동하여 도로명주소(시도/시군구/읍면동/법정리/도로명/지하여부/건물 본번/건물 부번), 도로명주소(전체) 컬럼을 추가합니다.
```
numaddr_df = NumaddrDataFrame(source_df)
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
df = RoadnameDataFrame(source_df)
```
**param**
source_df: 도로명주소 컬럼을 포함하는 Spark DataFrame




