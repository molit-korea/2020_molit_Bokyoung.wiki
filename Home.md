# 제목 : 교통 빅데이터를 활용한 코로나 예측 모델

# 목차

0.패키지

1. 데이터 탐색 및 분석
  1.1 Tableau - 2019/2020 지하철 및 여객 승.하차 인원 대비 코로나 확진자 수
  1.2 Tableau - 2020 서울/경기도 지하철 이용객 수
  1.3 Tableau - 2020 서울/경기도 통행건수 및 코로나
  1.4 모델 자료 만들기
2. 모델링
  2.1 자료 전처리
  2.2 훈련 및 검증 자료
  2.3 Random Forest
  2.4 Gradient Boosting Machine
  2.5 XGBoost
  2.6 Light GBM
  2.7 CatBoost
  2.8 결과 정리

3. 모델 해석
  3.1 서울 / 경기도 교통량에 대한 모델에서의 해석
  3.2 코로나 예측 모델
  3.3 모델에 대한 결과 해석


# 들어가기에 앞서..

[내일부터 서울 시내버스 밤 9시 이후 감축운행](https://imnews.imbc.com/news/2020/society/article/5892951_32633.html)

![](https://user-images.githubusercontent.com/38639197/105456017-d400c680-5cc7-11eb-87f0-45fc49b58fa8.png)\

* 교통량 감소(또는 증가)와 코로나 증가(또는 감소)가 서로 상관관계가 있을까?
* 교통량(교통카드 결제내역) 감소가 주는 시사점
* 대중교통을 이용인원은 운행횟수(배차간격)에 영향을 받을 수 있을까?

# 활용데이터

* 시각화

  * 한국교통안전공단 교통카드 데이터
    * DM_PUBTRF_USESTF_T
    * DD_AREA
    * DM_STTN_T
    * DM_AVGTRFCTM_T
  * 한국철도공사 여객·광역 일별·역별 승하차 데이터
    * KR_TB_SBWY_STN_HR_CON_20190101_20190531_UTF8
    * KR_TB_SBWY_STN_HR_CON_20200101_20200531_UTF8
    * KR_TB_TR_STN_DAY_CON_20190101_20190531_UTF8
    * KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8
  * DS4C팀 COVID-19 데이터
    * PatientInfo
  * 외부 자료
    * 지하철 역 위.경도 자료

* 모델링

  * 한국교통안전공단 교통카드 데이터
    * DM_PUBTRF_USESTF_T
    * DM_STTN_SUPRT_T
    * DM_USESTF_SMY
  * 한국철도공사 여객·광역 일별·역별 승하차 데이터
    * KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8
  * DS4C팀 COVID-19 데이터
    * PatientInfo

# 분석 방법

* 시각화
  * 여객 및 광역 승하차량과 코로나 확진자 수의 연관성 시각화
  * 수도권 교통카드 자료(통행량)와 코로나 확진자 수를 연관시킨 시각화
  * 수도권 지하철 노선별/역별 이용인원 시각화

* 모델링
  * 방법 1
    * X : 코로나 / 버스, 지하철 이용량 / 주말 및 공휴일 / 정류장 수 / 시가화 면적 / 지역 공급도(과거 시점 자료)
    * Y : 교통량
    * 모델 : Random Forest / GBM / XGBoost / Light GBM / CatBoost
  * 방법 2
    * X : 교통량 / 버스, 지하철 이용량 / 주말 및 공휴일 / 정류장 수 / 시가화 면적 / 지역 공급도(과거 시점 자료)
    * Y : 코로나
    * 모델 : CatBoost


# 결과

2019년에 비하여 2020년의 지하철 및 여객 이용량이 급격히 감소하였으며, 그 감소요인은 코로나 국내확산에 의한 것으로 확인되었다.
코로나 확산이 국민들의 전체 이동량에 영향을 주는 것인지 확인하기 위하여 인구가 밀집해있는 수도권을 중심으로 교통량을 확인했으며,
그 결과 첫 확진자가 발생하면서 약간의 교통량 감소가 있었으며, 2월 18일 대구에서 대규모 집단감염이 발생한 후 재택근무를 실시하게 되면서 교통량이 큰 폭으로 감소하였다.
3, 4월에 코로나 유행이 점차 가라앉으며 교통량이 다시 증가하게 되었다. 4월 말~ 5월 초 황금연휴 기간 이후 생활 속 거리 두기로 전환됨에 따라 수도권에서 지역 내 집단감염이 발생하여 교통량이 소폭 감소하였다.


지하철 전체적인 이용객 수를 살펴보면 코로나 확산에 의해 이용객 수가 급격히 하락한 것을 알 수 있다.
먼저 1월 25일 이후 우한에서 코로나 바이러스가 유행하기 시작했을 때 전체 평균 9% 정도로 소폭 감소하였고, 국내에서 확진자가 점차 늘어나기 시작한 2월 18일 이후에는 평균 20% 정도로 대폭 감소하였다.
그 이후에는 Epidemic Curve의 하락하는 지점 (대략 3/1)부터 다시 천천히 이용객 수가 회복하는 것으로 보인다.


지하철 이용객 수의 감소의 가장 큰 이유는 수도권 전체인구의 이동량이 줄었고, 재택근무로 인하여 출퇴근하는 인원이 줄어든 영향이 크기 때문이다.
두 가지 이유로 꼽을 수 있었던 가장 큰 단서는 일주일 단위로 반복되는 이용량 패턴으로서 찾을 수 있었다.
주말과 공휴일에는 급격히 떨어지고, 월요일에 급격히 증가하며 일부지만 수요일 혹은 목요일에 살짝 감소하며, 금요일에는 뾰족한 산을 보이고 주말이 돌아오면 다시 감소한다.
이로써 이용객의 이동 패턴의 변화가 아닌 단순하게 이용객이 감소했다고 유추할 수 있었다.


특히 서울역과 용산역은 직장뿐만 아니라 기차를 타는 사람들이 많이 찾는 역으로 다른 역들에 비해 감소 폭이 매우 컸고, 3, 4월이 지났을 때도 다시 돌아오는 상승세가 매우 약하다.
특히 공항철도 이용객은 코로나가 잠식되기 전까지는 회복이 어려울 것으로 보인다.


하지만 머지않아 다른 역들처럼 다시 회복할 수 있다고 가정하면 전체 지하철 이용객은 다시 늘어날 것이다.
그럴 때 다른 교통수단에 비해 더욱 폐쇄적인 구조를 갖는 지하철은 잠재적 위험구역이 아닌 실제 화약고가 될 수 있는 조건을 갖고 있다.

따라서 열차 도착 시간 간격을 좁히거나 원래의 배차 간격을 유지하여 승객 간의 안전거리 확보가 될 수 있게 하는 것이 필요하다.


이 자료의 형태는 시간에 따라 자료의 값이 계속 바뀌는 다이내믹 데이터 마트(Dynamic data mart)로 구성되어있다.
이러한 자료를 분석하기 위하여 트리 기반 모형을 통해 예측을 진행하였다.
코로나 확진자 수에 어떤 요인들이 영향을 미치는지 정확히 알아보기 위해서 모델링을 수행한 결과, weekday, 하루/이틀/사흘 전 교통량이 유의하게 코로나 확진자 수에 영향(가중치, Shapley value)을 주는 것으로 확인된다.

# 제언

결과를 바탕으로 다음과 같은 몇가지 방안을 제시할 수 있다.

* 휴일이 코로나 감염자 수에 직접적인 영향을 주는 것을 확인하였으므로 휴일 이후에 확산을 방지하기 위하여 사람들의 이동을 자발적으로 줄이기 위한 대책 마련이 필요하다고 생각된다.
* 따라서 하이패스, 교통카드, 통신사, 이동시간 자료 등을 활용하여 연휴동안 지역 이탈률을 계산하여, 국민들에게 날씨예보나 네비게이션 어플 등을 통해 추가적으로 공개하여 불필요한 이동량을 줄여야 한다.
* 공휴일의 길이가 길수록 집단감염 발생 위험이 높아지므로 대체공휴일 지정에 있어서 좀 더 신중을 가해야 한다.
* 평일에는 출퇴근으로 인한 고정 이용객들이 있기 때문에 사회적거리유지를 위하여 집중운행시간을 두어 그 시간대에 승객들이 같은 공간에 밀집되지 않도록 운행량을 늘려야 한다.

# 0. 패키지


<pre>
<code>
from IPython.core.interactiveshell import InteractiveShell
InteractiveShell.ast_node_interactivity = "all"
from IPython.core.display import display, HTML
display(HTML("<style>.container { width:90% !important; }</style>"))
</code>
</pre>

<pre>
<code>
# base
import pandas as pd
import numpy as np
import matplotlib
import matplotlib.pyplot as plt
import joblib
import datetime

# model 
import sklearn
from sklearn.model_selection import train_test_split, cross_val_score, KFold, GridSearchCV
from sklearn.tree import DecisionTreeRegressor, export_graphviz # DecisionTreeClassifier
from sklearn.ensemble import BaggingRegressor, RandomForestRegressor, GradientBoostingRegressor # BaggingClassifier, RandomForestClassifier 
from sklearn.metrics import mean_squared_error, confusion_matrix, classification_report, mean_absolute_error
import xgboost as xgb
from xgboost import plot_tree
import lightgbm as lgb
import catboost

# model Bayesian Optimization
from bayes_opt import BayesianOptimization

# model interpretation
import shap
shap.initjs()

import warnings                             
warnings.filterwarnings("ignore") 

%matplotlib inline
plt.style.use('seaborn-white')

from IPython.display import IFrame, HTML
</code>
</pre>

# 1. 데이터 탐색 및 분석

## 1.1 Tableau - 2019/2020 지하철 및 여객 승.하차 인원 대비 코로나 확진자 수

### 1.1.1 자료 불러오기 - 지하철

<pre>
<code>
patient = pd.read_csv('../data/PatientInfo.csv')
sbwy2019 = pd.read_csv('../data/KR_TB_SBWY_STN_HR_CON_20190101_20190531_UTF8.csv')
sbwy2020 = pd.read_csv('../data/KR_TB_SBWY_STN_HR_CON_20200101_20200531_UTF8.csv')</code>
</pre>

### 1.1.2 코로나 확진자 자료 정리

<pre>
<code>
patient['confirmed_date'] = pd.to_datetime(patient['confirmed_date'], format = '%Y-%m-%d')

patient = patient.set_index('confirmed_date')

confirmed = patient.resample('1D').count()
confirmed = confirmed['patient_id']
confirmed = pd.DataFrame(confirmed)
confirmed.columns = ['count']

confirmed.reset_index(drop = False, inplace = True)

confirmed.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456666-ea5b5200-5cc8-11eb-8ef0-636ea8f17cbf.png)

<pre>
<code>
def datetime_to_monthday(x):
    x = str(x)
    x = x.replace(" ", "")
    x = x.replace(",", "")
    x = x.replace("-", "")
    x = x.replace(":", "")
    return(x[ 4:8 ]) 

confirmed['confirmed_date'] = confirmed['confirmed_date'].apply(datetime_to_monthday)
confirmed
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456813-28f10c80-5cc9-11eb-8c4c-9bbb0b143f1e.png)

### 1.1.3 subway 자료 정리 - 지하철

<pre>
<code>
sbwy2019.columns = ['Date', 'stn_no', 'stn_name', 'time', 'abrd', 'goff']
sbwy2020.columns = ['Date', 'stn_no', 'stn_name', 'time', 'abrd', 'goff']
</code>
</pre>


<pre>
<code>
def space_comma_remove(x):
    x = x.replace(" ", "")
    x = x.replace(",", "")
    return x

sbwy2019['abrd'] = sbwy2019['abrd'].apply(space_comma_remove)
sbwy2019['goff'] = sbwy2019['goff'].apply(space_comma_remove)

sbwy2020['abrd'] = sbwy2020['abrd'].apply(space_comma_remove)
sbwy2020['goff'] = sbwy2020['goff'].apply(space_comma_remove)
</code>
</pre>

<pre>
<code>
sbwy2019['abrd'] = np.where(sbwy2019['abrd'] == '-', 0, sbwy2019['abrd'])
sbwy2019['goff'] = np.where(sbwy2019['goff'] == '-', 0, sbwy2019['goff'])

sbwy2020['abrd'] = np.where(sbwy2020['abrd'] == '-', 0, sbwy2020['abrd'])
sbwy2020['goff'] = np.where(sbwy2020['goff'] == '-', 0, sbwy2020['goff'])
</code>
</pre>


<pre>
<code>
def error_to_zero(a) :
    try:
        my_value = int(a)
    except TypeError:
        my_value = 0
    return my_value

sbwy2019['abrd'] = sbwy2019['abrd'].apply(error_to_zero)
sbwy2019['goff'] = sbwy2019['goff'].apply(error_to_zero)

sbwy2020['abrd'] = sbwy2020['abrd'].apply(error_to_zero)
sbwy2020['goff'] = sbwy2020['goff'].apply(error_to_zero)
</code>
</pre>

<pre>
<code>
sbwy2019 = sbwy2019.astype({'Date' : str, 'stn_no' : str})
sbwy2020 = sbwy2020.astype({'Date' : str, 'stn_no' : str})

sbwy_sum_2019 = sbwy2019.groupby(sbwy2019['Date']).sum()
sbwy_sum_2020 = sbwy2020.groupby(sbwy2020['Date']).sum()

sbwy_sum_2019["total"] = sbwy_sum_2019['abrd'] + sbwy_sum_2019['goff']
sbwy_sum_2020["total"] = sbwy_sum_2020['abrd'] + sbwy_sum_2020['goff']

del sbwy_sum_2019['abrd']
del sbwy_sum_2019['goff']

del sbwy_sum_2020['abrd']
del sbwy_sum_2020['goff']

sbwy_sum_2019.reset_index(drop = False, inplace = True)
sbwy_sum_2020.reset_index(drop = False, inplace = True)

sbwy_sum_2019['Date'] = sbwy_sum_2019['Date'].apply(datetime_to_monthday)
sbwy_sum_2020['Date'] = sbwy_sum_2020['Date'].apply(datetime_to_monthday)

sbwy_sum_2019
sbwy_sum_2020
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456902-50e07000-5cc9-11eb-989b-798578c12182.png)

### 1.1.4 sbwy_sum_2019에서 2019년 2월 29일 자료 생성 - 지하철

<pre>
<code>
before1 = sbwy_sum_2019[sbwy_sum_2019['Date'] == '0228']['total']
after1 = sbwy_sum_2019[sbwy_sum_2019['Date'] == '0301']['total']
</code>
</pre>

<pre>
<code>
sbwy_sum_2019 = pd.DataFrame(np.insert(sbwy_sum_2019.values, 59, values = ["0229", int((before1.values + after1.values) / 2)], axis =  0))
sbwy_sum_2019.columns = ['Date', 'total']
sbwy_sum_2019 = sbwy_sum_2019.astype({'total' : int})
sbwy_sum_2019
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456990-74a3b600-5cc9-11eb-9dcc-b8e83f755d5c.png))

### 1.1.5 Tableau 자료 만들기 및 저장 - 지하철

<pre>
<code>
confirmed.columns = ['Date', 'count']
</code>
</pre>

<pre>
<code>
sbwy_2019_2020 = pd.merge(sbwy_sum_2019, sbwy_sum_2020, how = 'inner', on = 'Date')
sbwy_2019_2020
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457058-8edd9400-5cc9-11eb-9e34-ed4316f30ee2.png)

<pre>
<code>
sbwy_2019_2020_confirmed = pd.merge(sbwy_2019_2020, confirmed, how = 'outer', on = 'Date')

sbwy_2019_2020_confirmed.columns = [ 'date', '2019', '2020', 'corona' ]

def con_2020( x ) :
    x = "2020" + x
    return x

sbwy_2019_2020_confirmed['date'] = sbwy_2019_2020_confirmed['date'].apply(con_2020)
sbwy_2019_2020_confirmed
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457166-b59bca80-5cc9-11eb-9b96-cd506f55dac8.png)

<pre>
<code>
def scaling( x ) : 
    x = ( x / 10000 )
    return x

sbwy_2019_2020_confirmed['2019'] = sbwy_2019_2020_confirmed['2019'].apply(scaling)
sbwy_2019_2020_confirmed['2020'] = sbwy_2019_2020_confirmed['2020'].apply(scaling)
</code>
</pre>

<pre>
<code>
def gather( df, key, value, cols ) :
    id_vars = [ col for col in df.columns if col not in cols ]
    id_values = cols
    var_name = key
    value_name = value
    return pd.melt( df, id_vars, id_values, var_name, value_name )
    
sbwy_2019_2020_confirmed = gather( sbwy_2019_2020_confirmed, "year", "count", [ '2019', '2020', 'corona' ] )
</code>
</pre>

<pre>
<code>
sbwy_2019_2020_confirmed
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457263-dc5a0100-5cc9-11eb-94e2-87f6861fe47f.png)

<pre>
<code>
sbwy_2019_2020_confirmed.to_csv( "../data/sbwy_2019_2020_confirmed_nan.csv", index = False)
</code>
</pre>

### 1.1.6 자료 불러오기 - 여객

<pre>
<code>
trn2019 = pd.read_csv("../data/KR_TB_TR_STN_DAY_CON_20190101_20190531_UTF8.csv")
trn2020 = pd.read_csv("../data/KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8.csv")</code>
</pre>

### 1.1.7 trn 자료 정리 - 여객

* 여객 자료는 일자별 승하차 수가 동일함

<pre>
<code>
trn2019.columns = ['Date', 'stn_no', 'stn_name', 'abrd', 'goff']
trn2020.columns = ['Date', 'stn_no', 'stn_name', 'abrd', 'goff']
</code>
</pre>

<pre>
<code>
trn2019['abrd'] = trn2019['abrd'].apply(space_comma_remove)
trn2019['goff'] = trn2019['goff'].apply(space_comma_remove)

trn2020['abrd'] = trn2020['abrd'].apply(space_comma_remove)
trn2020['goff'] = trn2020['goff'].apply(space_comma_remove)
</code>
</pre>

<pre>
<code>
trn2019['abrd'] = np.where(trn2019['abrd'] == '-', 0, trn2019['abrd'])
trn2019['goff'] = np.where(trn2019['goff'] == '-', 0, trn2019['goff'])

trn2020['abrd'] = np.where(trn2020['abrd'] == '-', 0, trn2020['abrd'])
trn2020['goff'] = np.where(trn2020['goff'] == '-', 0, trn2020['goff'])
</code>
</pre>

<pre>
<code>
trn2019['abrd'] = trn2019['abrd'].apply(error_to_zero)
trn2019['goff'] = trn2019['goff'].apply(error_to_zero)

trn2020['abrd'] = trn2020['abrd'].apply(error_to_zero)
trn2020['goff'] = trn2020['goff'].apply(error_to_zero)
</code>
</pre>


<pre>
<code>
trn_sum_2019 = trn2019.groupby(trn2019['Date']).sum()
trn_sum_2020 = trn2020.groupby(trn2020['Date']).sum()

trn_sum_2019.reset_index(drop = False, inplace = True)
trn_sum_2020.reset_index(drop = False, inplace = True)

trn_sum_2019 = trn_sum_2019.drop(['stn_no', 'abrd'], axis = 1).rename(columns = {'goff' : 'total'})
trn_sum_2020 = trn_sum_2020.drop(['stn_no', 'abrd'], axis = 1).rename(columns = {'goff' : 'total'})

trn_sum_2019['Date'] = trn_sum_2019['Date'].apply(datetime_to_monthday)
trn_sum_2020['Date'] = trn_sum_2020['Date'].apply(datetime_to_monthday)

trn_sum_2019
trn_sum_2020
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457442-2fcc4f00-5cca-11eb-92f8-d1b68c8c275f.png)

### 1.1.8 trn_sum_2019에서 2019년 2월 29일 자료 생성 - 지하철

<pre>
<code>
before1 = trn_sum_2019[trn_sum_2019['Date'] == '0228']['total']
after1 = trn_sum_2019[trn_sum_2019['Date'] == '0301']['total']
</code>
</pre>


<pre>
<code>
trn_sum_2019 = pd.DataFrame(np.insert(trn_sum_2019.values, 59, values = ["0229", int((before1.values + after1.values) / 2)], axis =  0))
trn_sum_2019.columns = ['Date', 'total']
trn_sum_2019 = trn_sum_2019.astype({'total' : int})
trn_sum_2019</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457642-7e79e900-5cca-11eb-96ed-afcd0a9313a7.png)

### 1.1.9 Tableau 자료 만들기 및 저장 - 여객

<pre>
<code>
confirmed.columns = ['Date', 'count']

trn_2019_2020 = pd.merge( trn_sum_2019, trn_sum_2020, how = 'inner', on = 'Date' )

trn_2019_2020_confirmed = pd.merge(trn_2019_2020, confirmed, how = 'outer', on = 'Date')

trn_2019_2020_confirmed.columns = [ 'date', '2019', '2020', 'corona' ]

trn_2019_2020_confirmed['date'] = trn_2019_2020_confirmed['date'].apply(con_2020)

trn_2019_2020_confirmed
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457714-9cdfe480-5cca-11eb-85c7-4d5bc26bd8fc.png)

<pre>
<code>
def scaling( x ) : 
    x = ( x / 1000 )
    return x

trn_2019_2020_confirmed['2019'] = trn_2019_2020_confirmed['2019'].apply(scaling)
trn_2019_2020_confirmed['2020'] = trn_2019_2020_confirmed['2020'].apply(scaling)
</code>
</pre>

<pre>
<code>
trn_2019_2020_confirmed = gather(trn_2019_2020_confirmed, "year", "count", [ '2019', '2020', 'corona' ])
</code>
</pre>

<pre>
<code>
trn_2019_2020_confirmed
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457798-bc770d00-5cca-11eb-84e8-d8b963bfd4eb.png)

<pre>
<code>
trn_2019_2020_confirmed.to_csv( "../data/trn_2019_2020_confirmed_nan.csv", index = False)
</code>
</pre>

### 1.1.10 Tableau 결과 시각화

<pre>
<code>
IFrame('https://public.tableau.com/views/333_15990593067360/1?:language=ko&:showVizHome=no&:embed=true', width = 1600, height = 800)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458230-81c1a480-5ccb-11eb-919f-b499c3e4ab10.png)


<pre>
<code>
tabluau_sbwy_corr = pd.read_csv("../data/sbwy_2019_2020_confirmed_corr.csv")
tabluau_trn_corr = pd.read_csv("../data/trn_2019_2020_confirmed_corr.csv")

print('지하철 - 2020년 지하철 이용량 및 코로나 상관관계')
tabluau_sbwy_corr[['2020', 'corona']].corr(method = 'pearson')

print('여객 - 2020년 여객 이용량 및 코로나 상관관계')
tabluau_trn_corr[['2020', 'corona']].corr(method = 'pearson')
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458314-a74eae00-5ccb-11eb-84a6-d79f2cbebaa5.png)

### 1.1.11 결과 정리
위 두 개의 그래프는 코로나 확진자 수에 따른 2019, 2020년 지하철 및 여객 이용량을 보여주는 그래프이다. 지하철과 여객 이용 인원의 단위와 코로나 확진자 수의 단위 차이가 커서 한눈에 추세를 비교하기 어려워 이용 인원을 1000과 10000으로 나누는 작업을 했다.
(지하철 최소 이용 인원 : 197,100 명, 여객 최소 이용 인원 : 288,100 명, 코로나 최고 확진자 수 : 145 명)

코로나19의 상황이 심각하기 이전의 2019년, 2020년의 동시기를 보면 이용량에 있어 큰 차이를 보이지 않는다. 하지만 코로나 확진자의 수가 급증하기 시작한 2월 23일 전후로 비교해 보았을 때, 2019년도에 비해 2020년도의 여객 이용량이 급하락하는 것을 확인할 수 있다. 확진자 수가 급증한 초기 이후에도 2020년도의 지하철 및 여객 이용량은 2019년도의 것을 따라잡지 못한다.

따라서 위 그래프와 상관계수를 확인한 결과, 코로나 확진자 수가 증가함에 따라 여객 이용량이 감소하는 음의 관계를 확인할 수 있다.


## 1.2 Tableau - 2020 서울/경기도 지하철 이용객 수

### 1.2.1 자료 불러오기

<pre>
<code>
data1 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 79560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data2 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 89560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data3 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 99560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data4 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 109560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data5 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 119560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data6 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 129560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)
data7 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = 139560000, nrows = 1e7, usecols = [2, 3, 7,8,9,10,11,12,13] ,sep='|', header = None)

data = pd.concat([data1, data2, data3, data4, data5, data6, data7])

columns = ['운행 일자', '요일 구분', '교통수단 구분 코드', '노선ID', 
           '정류장ID', '시도 코드', '시군구 코드', '이용 지역 코드', '이용인원'] # 테이블 정의서 참조
data.columns = columns
</code>
</pre>

### 1.2.2 지하철 이용량 추출

<pre>
<code>
data = data[data['교통수단 구분 코드'] == 'T']

# 중간 저장
data.to_csv("../data/subway_data_save.csv", index = False)
</code>
</pre>

<pre>
<code>
data = pd.read_csv("../data/subway_data_save.csv")
data.shape
</code>
</pre>

(868917, 9)

### 1.2.3 시도 및 시군구 코드 자료 불러오기


<pre>
<code>
area = pd.read_csv("../data/DD_AREA.dat", skiprows = [0, 1e7], nrows = 1e7, sep = '|', header = None)

area.columns = ['지역 구분', '시도 코드', '시군구 코드', '이용 지역 코드', '시도명', '시군구 명', '읍면동 명']
area.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458459-f5fc4800-5ccb-11eb-805a-3fb77d1e4be8.png)

<pre>
<code>
print(area[['시도 코드', '시도명']].drop_duplicates())
</code>
</pre>

       시도 코드      시도명

0         11    서울특별시

492       26    부산광역시

763       27    대구광역시

1071      28    인천광역시

1360      29    광주광역시

1568      30    대전광역시

1751      31    울산광역시

1959      36  세종특별자치시

2110      41      경기도

4318      42      강원도

5791      43     충청북도

7426      44     충청남도

9701      45     전라북도

11591     46     전라남도

14585     47     경상북도

17928     48     경상남도

20328     50  제주특별자치도


### 1.2.4 서울특별시 및 경기도만 추출


<pre>
<code>
sbwy = data[(data['시도 코드'] == 11) | (data['시도 코드'] == 41)]
sbwy['시도 코드'].unique()
</code>
</pre>

array([11, 41], dtype=int64)

<pre>
<code>
sbwy.head()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105458550-27751380-5ccc-11eb-9255-41fbcd1c1252.png)

### 1.2.5 자료 병합

<pre>
<code>
m_sbwy = pd.merge(sbwy, area, how = 'left', on = '이용 지역 코드')
m_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458615-4673a580-5ccc-11eb-8aab-41a3f707c91c.png)

<pre>
<code>
m_sbwy = m_sbwy.drop(['교통수단 구분 코드', '지역 구분', '시도 코드_y', '시군구 코드_y'], axis = 1)
m_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458656-568b8500-5ccc-11eb-9578-32d36bbf7d41.png)

### 1.2.6 STTN 데이터 불러오기 및 전처리

<pre>
<code>
sttn = pd.read_csv("../data/DM_STTN_T.dat", sep = '|', header = None)

sttn.columns = ['운행 일자', '정산사 ID', '정산 지역 코드', '교통수단 구분 코드', '정류장ID', '정류장 명칭',
               '정류장 ARS 번호', '시도 코드', '시군구 코드', '이용 지역 코드', '노선 수']

sttn = sttn[sttn['교통수단 구분 코드'] == 'T'] 

sudo_sttn = sttn[(sttn['시도 코드'] == 11) | (sttn['시도 코드'] == 41)]
sudo_sttn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458722-6f943600-5ccc-11eb-95de-9757d23ee397.png)

<pre>
<code>
sub_name = sudo_sttn[['정류장ID', '정류장 명칭']]
</code>
</pre>

<pre>
<code>
sudo_sttn['정류장ID'].nunique()
sudo_sttn['정류장 명칭'].nunique()
</code>
</pre>


609
620

* "서울 [1호선]" , "서울역 [1호선]" 과 같이 역 이름이 중복된 경우가 있기 때문에 정리를 해줌.


<pre>
<code>
sub_name = sub_name.drop_duplicates(subset= '정류장ID', keep = 'last')
sub_name
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458829-96526c80-5ccc-11eb-83e2-b46b3ccd41d6.png)

<pre>
<code>
sub_name = sub_name.sort_values('정류장ID', ascending=True).reset_index()
sub_name = sub_name[['정류장ID', '정류장 명칭']]
sub_name
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458868-a79b7900-5ccc-11eb-86bb-d88fd6fb5857.png))

### 1.2.7 지하철 역이름 데이터 생성

* 시도명, 시군구명, 읍면동명의 정확한 주소명과 정류장의 명칭을 알 수 없는 자료 제거
* 또한 노선ID도 '~'라는 알 수 없는 특수문자들 제거

<pre>
<code>
m_sbwy[m_sbwy['시도명'].isnull()]
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105458962-cac62880-5ccc-11eb-8ed9-8193a145aaaa.png)

<pre>
<code>
m_sbwy = m_sbwy[m_sbwy['노선ID'] != '~']
m_sbwy = m_sbwy.astype({'정류장ID' : int})
m_sbwy.dtypes
</code>
</pre>

운행 일자        int64

요일 구분        int64

노선ID        object

정류장ID        int32

시도 코드_x      int64

시군구 코드_x     int64

이용 지역 코드     int64

이용인원         int64

시도명         object

시군구 명       object

읍면동 명       object

dtype: object

<pre>
<code>
sub_name['정류장ID'].nunique()
m_sbwy['정류장ID'].nunique()
</code>
</pre>

609

609

### 1.2.8 m_sbwy와 sub_name 자료 병합


<pre>
<code>
sudo = pd.merge(m_sbwy, sub_name, how = "left", on = '정류장ID')

sudo.shape

sudo.isnull().sum()

sudo
</code>
</pre>

(585946, 12)

운행 일자       0

요일 구분       0

노선ID        0

정류장ID       0

시도 코드_x     0

시군구 코드_x    0

이용 지역 코드    0

이용인원        0

시도명         0

시군구 명       0

읍면동 명       0

정류장 명칭      0

dtype: int64

![](https://user-images.githubusercontent.com/38639197/105459142-124cb480-5ccd-11eb-9242-ca52d0a41820.png)

### 1.2.9 지하철역 위.경도


<pre>
<code>
import pickle

coord = pickle.load(open("../data/coord.p", "rb"))
</code>
</pre>

<pre>
<code>
coord = pd.DataFrame(coord)
coord = coord.T
coord.columns = ['lat', 'lon']

coord = coord.reset_index()
coord.columns = ['지하철이름', '위도', '경도']

coord
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459214-301a1980-5ccd-11eb-8903-e8eedb8fd130.png)

### 1.2.10 sub_name와 coord 자료 병합

<pre>
<code>
sub_coord = sub_name.copy()

sub_coord[['지하철이름', '호선']] = pd.DataFrame(sub_coord['정류장 명칭'].str.split(" ").tolist())
sub_coord = pd.merge(sub_coord, coord, how = 'left', on = '지하철이름')

sub_coord = sub_coord[['정류장ID', '정류장 명칭', '위도', '경도']]

sub_coord
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459265-4de77e80-5ccd-11eb-8323-8bb518d88dd2.png)

### 1.2.11 sudo와 sub_coord 자료 병합


<pre>
<code>
sudo_user = sudo.merge(sub_coord, how = 'left', on = '정류장ID')

sudo_user = sudo_user.drop(['노선ID', '시도 코드_x', '시군구 코드_x', '이용 지역 코드', '정류장 명칭_y'], axis = 1)
sudo_user.columns = ['운행일자', '요일 구분', '정류장ID', '이용인원', '시도 명', '시군구 명', '읍면동 명',
                  '정류장 명칭', '위도', '경도']

sudo_user.shape

sudo_user.head()
</code>
</pre>

(585946, 10)

![](https://user-images.githubusercontent.com/38639197/105459318-66579900-5ccd-11eb-9103-794081267e71.png)

### 1.2.12 정류장 명칭에서 노선명 추출

<pre>
<code>
sudo_user[['d', '노선명']] = pd.DataFrame(sudo_user['정류장 명칭'].str.split(" ").tolist())
del sudo_user['d']

def s_remove(x) :
    x = x.replace("[", "")
    x = x.replace("]", "")
    return(x)

sudo_user['노선명'] = sudo_user['노선명'].apply(s_remove)
sudo_user.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459376-7c655980-5ccd-11eb-9786-26eb90a692bb.png)

### 1.2.13 Tableau 자료 만들기 및 저장

<pre>
<code>
sudo_metro = sudo_user[['운행일자', '요일 구분', '정류장ID', "이용인원", '정류장 명칭', '노선명', '위도', '경도', 
                      '시도 명', '시군구 명', '읍면동 명']]
sudo_metro.head()

sudo_metro.to_csv("../data/sudo_metro.csv", encoding = "cp949", index = False)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459444-9a32be80-5ccd-11eb-8f22-5b900829385c.png)


### 1.2.14 Tableau 결과 시각화

<pre>
<code>
IFrame('https://public.tableau.com/views/3_15990617149620/sheet0?language=ko&:showVizHome=no&:embed=true', width = 1600, height = 800)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459550-c3ebe580-5ccd-11eb-8c5d-6340b5047176.png)

### 1.2.15 결과 정리

모든 노선별. 지하철역별 이용객 수를 살펴보면 알 수 있듯이 코로나 확산에 위해 이용객 수가 하락한 것을 알 수 있다. 먼저 1월 25일 이후 우한에서 코로나 바이러스가 발현되었을 때 전체 평균 9% 정도 소폭 감소했고, 국내에서 확진자가 점차 늘어나기 시작(에피데믹 커브의 시작)이라고 볼 수 있는 2월 19일 이후에는 평균 20% 정도로 대폭감소하였다. 그 후에 에피데믹 커브(전국 코로나 확진자 수)의 하락하는 지점 (3/1)부터 다시 천천히 이용객 수가 회복하는 것으로 보인다.

지하철 이용객 수의 감소의 가장 큰 이유는 수도권 전체인구의 이동량이 줄었고, 재택근무로 인하여 출퇴근하는 인원이 줄어든 영향이 크기 때문이다. 두가지 이유로 꼽을 수 있었던 가장 큰 단서는 일주일단위로 반복되는 이용량 패턴으로서 찾을 수 있었다. 주말과 공휴일에는 급격히 떨어지고, 월요일에 급격히 증가하며 일부지만 수요일 혹은 목요일에 살짝 감소하며, 금요일에는 뾰족한 산을 보이고 주말이 돌아오면 다시 감소한다. 이로써 이용객의 이동 패턴의 변화가 아닌 단순하게 이용객이 감소했다고 유추할 수 있었다.

서울역과 용산역은 직장뿐만 아니라 기차를 타는 사람들이 많이 찾는 역으로 다른 역들에 비해 감소폭이 매우 컸고, 3,4월이 지났을 때도 다시 돌아오는 상승세가 매우 약하다. 특히 공항철도 이용객은 코로나가 잠식되기 전까지는 회복이 어려울 것으로 보인다.

하지만 머지않아 다른 역들처럼 다시 회복할 수 있을 것이라고 가정하면 전체 지하철 이용객은 다시 늘어날 것이다. 그럴 때 다른 교통수단에 비해 더욱 폐쇄적인 구조를 갖는 지하철은 잠재적 위험구역이 아닌 실제 화약고가 될 수 있는 조건을 갖고 있다.

따라서 열차 도착시간 간격을 좁히거나 원래의 배차 간격을 유지하여 승객간의 안전거리 확보가 될 수 있게하는 것이 필요하다.


## 1.3 Tableau - 2020 서울/경기도 통행건수 및 코로나

### 1.3.1 자료 불러오기

<pre>
<code>
# 코로나 자료
covid = pd.read_csv('../data/PatientInfo.csv', encoding = 'UTF-8',sep = ',')
covid = covid[covid.province.isin(['서울', '경기도'])]
covid.head()

# 시도 및 시군구 코드 자료
area = pd.read_csv('../data/DD_AREA.dat', encoding = 'UTF-8', sep = '|', header = None)

area.columns = ['지역구분', '시도코드', '시군구코드', '이용지역코드', '시도명', '시군구명', '읍면동명']

del area['시도코드']
del area['시군구코드']
del area['읍면동명']

area = area[area.시도명.isin(['서울특별시', '경기도'])]
area.head()

# 평균통행시간
avgtime = pd.read_csv('../data/DM_AVGTRFCTM_T.dat', encoding = 'cp949', header = None, sep = "|")

avgtime.columns = ['연도','년월', '운행일자', '요일구분', '시간대', '이용자유형코드', '시도코드', '시군구코드', '이용지역코드', '통행건수', '통행시간']
avgtime.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459677-ff86af80-5ccd-11eb-9aa3-6a449313a818.png)

### 1.3.2 코로나 확진자 자료 정리


<pre>
<code>
# 시군구 자료 정리
covid['city'] = np.where(covid['city'] == '가평', '가평군',covid['city'])
covid['city'] = np.where(covid['city'] == '광주', '광주시',covid['city'])
covid['city'] = np.where(covid['city'] == '구리', '구리시', covid['city'])
covid['city'] = np.where(covid['city'] == '동구 구', '동작구', covid['city'])
covid['city'] = np.where(covid['city'] == '수원', '수원시', covid['city'])
covid['city'] = np.where(covid['city'] == '양평시', '양평군', covid['city'])
</code>
</pre>


<pre>
<code>
# 확진일자, 시도, 시군구 Groupby Sum
covid['count'] = 1
city_group = covid.groupby(['province','city', 'confirmed_date']).sum().reset_index(drop = False)
city_group = city_group.drop(['patient_id'], axis = 1)
city_group.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459729-1927f700-5cce-11eb-9c62-82d4f0f17632.png)


<pre>
<code>
# 해외 유입 등 시군구가 기타로 된 자료는 제거
corona = city_group[city_group['city'] != '기타'].reset_index(drop = True)
corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459811-34930200-5cce-11eb-8502-771016cd3bd0.png)

<pre>
<code>
# 시군구에 행정구역을 더 세밀하게 나누기 - Tableau에서 시각화를 위해
temp1 = corona[corona['city'] == '용인시'].replace(['용인시'], ['용인시 기흥구'])
temp2 = corona[corona['city'] == '용인시'].replace(['용인시'], ['용인시 수지구'])
temp3 = corona[corona['city'] == '용인시'].replace(['용인시'], ['용인시 처인구'])

temp4 = corona[corona['city'] == '안양시'].replace(['안양시'], ['안양시 동안구'])
temp5 = corona[corona['city'] == '안양시'].replace(['안양시'], ['안양시 만안구'])

temp6 = corona[corona['city'] == '안산시'].replace(['안산시'], ['안산시 단원구'])
temp7 = corona[corona['city'] == '안산시'].replace(['안산시'], ['안산시 상록구'])

temp8 = corona[corona['city'] == '수원시'].replace(['수원시'], ['수원시 권선구'])
temp9 = corona[corona['city'] == '수원시'].replace(['수원시'], ['수원시 영통구'])
temp10 = corona[corona['city'] == '수원시'].replace(['수원시'], ['수원시 장안구'])
temp11 = corona[corona['city'] == '수원시'].replace(['수원시'], ['수원시 팔달구'])

temp12 = corona[corona['city'] == '성남시'].replace(['성남시'], ['성남시 분당구'])
temp13 = corona[corona['city'] == '성남시'].replace(['성남시'], ['성남시 수정구'])
temp14 = corona[corona['city'] == '성남시'].replace(['성남시'], ['성남시 중원구'])

temp15 = corona[corona['city'] == '고양시'].replace(['고양시'], ['고양시 덕양구'])
temp16 = corona[corona['city'] == '고양시'].replace(['고양시'], ['고양시 일산동구'])
temp17 = corona[corona['city'] == '고양시'].replace(['고양시'], ['고양시 일산서구'])

corona = corona[corona['city'] != '용인시']
corona = corona[corona['city'] != '안양시']
corona = corona[corona['city'] != '안산시']
corona = corona[corona['city'] != '수원시']
corona = corona[corona['city'] != '성남시']
corona = corona[corona['city'] != '고양시']

corona = pd.concat([corona, temp1, temp2, temp3, temp4, temp5, temp6, temp7, temp8, temp9, temp10, 
                    temp11, temp12, temp13, temp14, temp15, temp16, temp17], axis = 0).reset_index(drop = True)
</code>
</pre>

<pre>
<code>
# 5월 31일까지의 자료만 이용해서 진행
corona['confirmed_date'] = pd.to_datetime(corona['confirmed_date'])
corona = corona[corona['confirmed_date'] < pd.to_datetime('2020-06-01')]
corona = corona.sort_values('confirmed_date').reset_index(drop = True)
corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459873-4e344980-5cce-11eb-8d64-c158a1b8aa87.png)

<pre>
<code>
covid = corona.copy()
covid = covid.rename(columns = {'confirmed_date':'운행일자', 'province':'시도', 'city':'시군구명'})
covid.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105459969-71f78f80-5cce-11eb-8f96-dc68e5088b8f.png)

<pre>
<code>
import re

def remove(x):
    return(re.sub('-', '', x))
</code>
</pre>

<pre>
<code>
covid['운행일자'] = covid['운행일자'].astype(str)
covid['운행일자'] = covid['운행일자'].apply(remove)
covid['운행일자'] = covid['운행일자'].astype(int)
covid.dtypes
</code>
</pre>

시도       object

시군구명     object

운행일자      int32

count     int64

dtype: object

### 1.3.3 Tableau 자료 만들기 및 저장

<pre>
<code>
# 평균통행시간 및 시도 및 시군구 지역코드 자료 병합
avgtime = pd.merge(avgtime, area, how = 'inner', on = '이용지역코드')

avgtime.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460059-93f11200-5cce-11eb-809d-dede27eb2fbc.png)

<pre>
<code>
# 병합 후 필요없는 자료 제거
avgtime = avgtime.drop(['연도', '년월', '이용자유형코드', '시도코드', '시군구코드', '이용지역코드', '통행시간',
                        '지역구분'], axis = 1)
</code>
</pre>

<pre>
<code>
# 통행건수 = 0 인 자료는 1로 바꿔줌
avgtime['통행건수'] = np.where(avgtime['통행건수'] == 0, 1, avgtime['통행건수'])
avgtime.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460139-af5c1d00-5cce-11eb-8a96-c39e4d2630f6.png)

<pre>
<code>
# 요일 추가
days = {'요일':['월', '화', '수', '목', '금', '토' ,'일'],
        '요일구분':[1, 2, 3, 4, 5, 6, 7]
       }
days = pd.DataFrame(days)

avgtime = pd.merge(avgtime, days, how = 'left', on = '요일구분').drop(['요일구분'], axis = 1)
avgtime.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460203-c7cc3780-5cce-11eb-9e38-09aea24d894a.png)


<pre>
<code>
# 일자 / 요일 / 시군구 / 시도 Groupby Sum
vi = avgtime.groupby(['운행일자','요일', '시군구명', '시도명']).sum().drop(['시간대'], axis = 1).reset_index(drop = False)
vi.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460245-d87cad80-5cce-11eb-8b41-d4fae80465cc.png)

<pre>
<code>
# 2020년 이후 자료만 사용
vi = vi[vi.운행일자 >= 20200101]
vi.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460294-f0543180-5cce-11eb-97a9-9461b4a0a0ff.png)

<pre>
<code>
# 코로나 자료 병합
vi = pd.merge(vi, covid, how = 'left', on = ['운행일자','시군구명']).drop(['시도'], axis = 1)
vi.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460367-06fa8880-5ccf-11eb-8029-edae40009748.png)

<pre>
<code>
# 공휴일 추가
vi['공휴일'] = np.where(vi['운행일자'].isin([20200101, 20200124, 20200125, 20200126, 20200127, 20200301, 20200415, 20200430, 20200505]), 1, 0)
vi.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460428-1aa5ef00-5ccf-11eb-9092-967b36c315ce.png)

<pre>
<code>
# 코로나 자료 결측치 0으로 대체
vi = vi.fillna(0)
vi['count'] = vi['count'].astype(int)
vi.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460467-2b566500-5ccf-11eb-8979-772d5fa6a38f.png)

<pre>
<code>
vi.to_csv('../data/plotdt2.csv',sep=',', header = False, index = False)
</code>
</pre>

### 1.3.4 Tableau 결과 시각화

<pre>
<code>
IFrame('https://public.tableau.com/views/2_15990561944190/1?:language=ko&:showVizHome=no&:embed=true', width = 1600, height = 800)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460558-50e36e80-5ccf-11eb-8901-51eeda604802.png)

### 1.3.5 결과 정리

* 2020 1월 ~ 5월까지 서울, 경기 수도권 지역의 통행량 및 코로나 발생을 비교
* 통행량은 card data의 통행건수를 통행량으로 사용

* 코로나 발생 현황에 따른 통행량 확인
  * 1월 20일 한국에서 첫 확진자 발생
  * 1월 24~25일은 설 연휴로 출퇴근 통행량이 줄어 전체적인 통행량이 줄어듬
  * 2월 18일 31번 확진자 발생
  * 2월 29일 확진자 수 813명
  * 4월 30일(부처님 오신 날) ~ 5월 5일(어린이 날) 황금연휴 --> 이태원 클럽 집단감염
  * 5월 6일 --> 생활 속 거리두기로 전환
  * 5월 7일 이태원 클럽 첫번째 확진자 발생

한국에서 첫 코로나 발생(1월 20일)과 설 연휴(1월 24일~27일), 우한에서 입국한 사람 중 확진자가 발생하면서 약간의 교통량 감소가 있었다. 그리고 2월 18일 대구에서 31번째 확진자가 발생하고 신천지 내 코로나 집단감염이 시작되면서 기업들이 재택근무를 실시하면서 교통량이 큰 폭으로 감소했다. 3, 4월에 신천지발 코로나 유행이 좀 가라앉으면서 다시 교통량이 조금씩 올라갔다. 교통량은 계속 증가했고 갑자기 교통량이 줄어든 4월 말 ~ 5월 초는 황금연휴기간이었다. 5월 6일부터 생활 속 거리두기로 전환되고 5월 8일 신천지 코로나 이후로 가장 많은 교통량을 기록했다. 5월 7일 확진자의 동선에 이태원 클럽이 있었고 집단감염으로 이어지면서 교통량이 소폭 줄어들었지만 1주일 후 다시 이태원 클럽 집단감염 전 통행량과 비슷한 추이로 돌아왔다. 수도권 대부분 출퇴근에 의한 통행량이 절대적이라 다른 지역에서도 이와 비슷하게 교통량의 증가 감소가 있었다.

가평군, 양평군은 4월 말 ~ 5월 초 황금연휴에 사람들이 많이 찾는 지역으로 통행량이 증가했으며 이태원 클럽 확진자가 발생한 이후 5월 9일 크게 감소했다.

위의 결과를 종합하면 대부분의 수도권 사람들이 일상생활에서는 출퇴근과 같이 정해진 이동을 보여주는 반면 휴일이 길어질수록 다른 지역으로 이탈하는 것을 확인할 수 있었다.


## 1.4 모델 자료 만들기

### 1.4.1 여객 자료 정리 - trn_2020

**1.4.1.1 KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8.csv 자료 정리**

<pre>
<code>
trn_2020 = pd.read_csv("../data/KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8.csv")
trn_2020.columns = ['Date', 'stn_no', 'stn_name', 'abrd', 'goff']

trn_2020.head()
trn_2020.dtypes
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105460680-80927680-5ccf-11eb-91ff-29d97e99d31b.png)

### 1.4.1.2 여객명에 따른 지역 자료 불러오기

![](https://user-images.githubusercontent.com/38639197/105460758-9acc5480-5ccf-11eb-8abf-78f81226d272.png)

### 1.4.1.3 자료 병합

<pre>
<code>
trn_2020 = trn_2020.merge(tr_stn_province, how = "left", on = 'stn_name')
trn_2020 = trn_2020[~trn_2020['province'].isnull()].reset_index(drop = True)
</code>
</pre>

### 1.4.1.4 승.하차 자료 타입 숫자로 변형하기

<pre>
<code>
def space_remove(x):
    x = x.replace(" ", "")
    return x

def comma_remove(x):
    x = x.replace(",", "")
    return x
</code>
</pre>

<pre>
<code>
trn_2020['abrd'] = trn_2020['abrd'].apply(space_remove)
trn_2020['goff'] = trn_2020['goff'].apply(space_remove)

trn_2020['abrd'] = trn_2020['abrd'].apply(comma_remove)
trn_2020['goff'] = trn_2020['goff'].apply(comma_remove)

trn_2020['abrd'] = np.where(trn_2020['abrd'] == '-', 0, trn_2020['abrd'])
trn_2020['goff'] = np.where(trn_2020['goff'] == '-', 0, trn_2020['goff'])
</code>
</pre>

<pre>
<code>
def error_to_zero(x) :
    try:
        my_value = int(x)
    except TypeError:
        my_value = 0
    return my_value
</code>
</pre>

<pre>
<code>
trn_2020['abrd'] = trn_2020['abrd'].apply(error_to_zero)
trn_2020['goff'] = trn_2020['goff'].apply(error_to_zero)
</code>
</pre>


<pre>
<code>
trn_2020 = trn_2020.astype({'Date' : str, 'stn_no' : str})
trn_2020 = trn_2020.groupby([trn_2020['Date'], trn_2020['province']]).sum()
trn_2020.reset_index(drop = False, inplace = True)

trn_2020.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460883-c6e7d580-5ccf-11eb-84a9-faf2aafe71e5.png)

<pre>
<code>
trn_2020 = trn_2020.rename(columns = {"abrd" : "trn_abrd", "goff" : "trn_goff"})
trn_2020['Date'] = pd.to_datetime(trn_2020['Date'], format = "%Y%m%d")
trn_2020.rename(columns = {'Date' : 'date'}, inplace = True)

trn_2020.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460939-db2bd280-5ccf-11eb-9558-c752742f6a52.png)

**1.4.1.5 모델에 사용할 변수 생성**

<pre>
<code>
trn_2020['trn_region_cnt'] = trn_2020['trn_abrd'] + trn_2020['trn_goff']

del trn_2020['trn_abrd']
del trn_2020['trn_goff']

trn_2020.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105460999-f39bed00-5ccf-11eb-85eb-c5c3b670ee73.png)

<pre>
<code>
t_1_region_trn = trn_2020.copy()

t_1_region_trn['date'] = t_1_region_trn['date'] + pd.to_timedelta(1, 'day')
t_1_region_trn.rename(columns = {'trn_region_cnt' : 't_1_region_trn_use_cnt'}, inplace = True)

t_1_region_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461051-06162680-5cd0-11eb-9793-428ef6695f26.png)

<pre>
<code>
t_2_region_trn = trn_2020.copy()

t_2_region_trn['date'] = t_2_region_trn['date'] + pd.to_timedelta(2, 'day')
t_2_region_trn.rename(columns = {'trn_region_cnt' : 't_2_region_trn_use_cnt'}, inplace = True)

t_2_region_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461124-1cbc7d80-5cd0-11eb-8290-b26e31be9651.png)

<pre>
<code>
t_3_region_trn = trn_2020.copy()

t_3_region_trn['date'] = t_3_region_trn['date'] + pd.to_timedelta(3, 'day')
t_3_region_trn.rename(columns = {'trn_region_cnt' : 't_3_region_trn_use_cnt'}, inplace = True)

t_3_region_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461172-33fb6b00-5cd0-11eb-984f-5b7a93db366d.png)

<pre>
<code>
# 전체 승.하차 이용 인원 합계
trn_kor_2020 = trn_2020.groupby('date').sum().reset_index(drop = False)
trn_kor_2020.rename(columns = {'trn_region_cnt' : 'trn_kor_cnt'}, inplace = True)

t_1_kor_trn = trn_kor_2020.copy()

t_1_kor_trn['date'] = t_1_kor_trn['date'] + pd.to_timedelta(1, 'day')
t_1_kor_trn.rename(columns = {'trn_kor_cnt' : 't_1_kor_trn_use_cnt'}, inplace = True)

t_1_kor_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461514-acfac280-5cd0-11eb-8fd1-8b892752187e.png)

<pre>
<code>
t_2_kor_trn = trn_kor_2020.copy()

t_2_kor_trn['date'] = t_2_kor_trn['date'] + pd.to_timedelta(2, 'day')
t_2_kor_trn.rename(columns = {'trn_kor_cnt' : 't_2_kor_trn_use_cnt'}, inplace = True)

t_2_kor_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461558-c00d9280-5cd0-11eb-972e-6edf52d4d8eb.png)

<pre>
<code>
t_3_kor_trn = trn_kor_2020.copy()

t_3_kor_trn['date'] = t_3_kor_trn['date'] + pd.to_timedelta(3, 'day')
t_3_kor_trn.rename(columns = {'trn_kor_cnt' : 't_3_kor_trn_use_cnt'}, inplace = True)

t_3_kor_trn.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461621-d582bc80-5cd0-11eb-8fbd-514b88708f98.png)

<pre>
<code>
trn_data = trn_2020[['date', 'province']].merge(t_1_region_trn, how = 'left', on = ['date', 'province'])
trn_data = trn_data.merge(t_2_region_trn, how = 'left', on = ['date', 'province'])
trn_data = trn_data.merge(t_3_region_trn, how = 'left', on = ['date', 'province'])

trn_data = trn_data.merge(t_1_kor_trn, how = 'left', on = ['date'])
trn_data = trn_data.merge(t_2_kor_trn, how = 'left', on = ['date'])
trn_data = trn_data.merge(t_3_kor_trn, how = 'left', on = ['date'])
</code>
</pre>

<pre>
<code>
trn_data.head(50)
</code>
</pre>

| date | province | t_1_region_trn_use_cnt | t_2_region_trn_use_cnt | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 강원도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 1 | 2020-01-01 | 경기도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2020-01-01 | 경상남도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | 2020-01-01 | 경상북도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | 2020-01-01 | 광주 | NaN | NaN | NaN | NaN | NaN | NaN |
| 5 | 2020-01-01 | 대구 | NaN | NaN | NaN | NaN | NaN | NaN |
| 6 | 2020-01-01 | 대전 | NaN | NaN | NaN | NaN | NaN | NaN |
| 7 | 2020-01-01 | 부산 | NaN | NaN | NaN | NaN | NaN | NaN |
| 8 | 2020-01-01 | 서울 | NaN | NaN | NaN | NaN | NaN | NaN |
| 9 | 2020-01-01 | 세종 | NaN | NaN | NaN | NaN | NaN | NaN |
| 10 | 2020-01-01 | 울산 | NaN | NaN | NaN | NaN | NaN | NaN |
| 11 | 2020-01-01 | 인천 | NaN | NaN | NaN | NaN | NaN | NaN |
| 12 | 2020-01-01 | 전라남도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 13 | 2020-01-01 | 전라북도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 14 | 2020-01-01 | 충청남도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 15 | 2020-01-01 | 충청북도 | NaN | NaN | NaN | NaN | NaN | NaN |
| 16 | 2020-01-02 | 강원도 | 45265.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 17 | 2020-01-02 | 경기도 | 83078.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 18 | 2020-01-02 | 경상남도 | 22170.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 19 | 2020-01-02 | 경상북도 | 57315.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 20 | 2020-01-02 | 광주 | 14157.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 21 | 2020-01-02 | 대구 | 60398.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 22 | 2020-01-02 | 대전 | 51166.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 23 | 2020-01-02 | 부산 | 61383.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 24 | 2020-01-02 | 서울 | 172600.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 25 | 2020-01-02 | 세종 | 8256.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 26 | 2020-01-02 | 울산 | 18079.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 27 | 2020-01-02 | 인천 | 1399.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 28 | 2020-01-02 | 전라남도 | 27096.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 29 | 2020-01-02 | 전라북도 | 31250.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 30 | 2020-01-02 | 충청남도 | 48463.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 31 | 2020-01-02 | 충청북도 | 25775.0 | NaN | NaN | 727850.0 | NaN | NaN |
| 32 | 2020-01-03 | 강원도 | 30420.0 | 45265.0 | NaN | 702242.0 | 727850.0 | NaN |
| 33 | 2020-01-03 | 경기도 | 87763.0 | 83078.0 | NaN | 702242.0 | 727850.0 | NaN |
| 34 | 2020-01-03 | 경상남도 | 22700.0 | 22170.0 | NaN | 702242.0 | 727850.0 | NaN |
| 35 | 2020-01-03 | 경상북도 | 59699.0 | 57315.0 | NaN | 702242.0 | 727850.0 | NaN |
| 36 | 2020-01-03 | 광주 | 12356.0 | 14157.0 | NaN | 702242.0 | 727850.0 | NaN |
| 37 | 2020-01-03 | 대구 | 61012.0 | 60398.0 | NaN | 702242.0 | 727850.0 | NaN |
| 38 | 2020-01-03 | 대전 | 48300.0 | 51166.0 | NaN | 702242.0 | 727850.0 | NaN |
| 39 | 2020-01-03 | 부산 | 52342.0 | 61383.0 | NaN | 702242.0 | 727850.0 | NaN |
| 40 | 2020-01-03 | 서울 | 172285.0 | 172600.0 | NaN | 702242.0 | 727850.0 | NaN |
| 41 | 2020-01-03 | 세종 | 8283.0 | 8256.0 | NaN | 702242.0 | 727850.0 | NaN |
| 42 | 2020-01-03 | 울산 | 17717.0 | 18079.0 | NaN | 702242.0 | 727850.0 | NaN |
| 43 | 2020-01-03 | 인천 | 1163.0 | 1399.0 | NaN | 702242.0 | 727850.0 | NaN |
| 44 | 2020-01-03 | 전라남도 | 22337.0 | 27096.0 | NaN | 702242.0 | 727850.0 | NaN |
| 45 | 2020-01-03 | 전라북도 | 27434.0 | 31250.0 | NaN | 702242.0 | 727850.0 | NaN |
| 46 | 2020-01-03 | 충청남도 | 49583.0 | 48463.0 | NaN | 702242.0 | 727850.0 | NaN |
| 47 | 2020-01-03 | 충청북도 | 28848.0 | 25775.0 | NaN | 702242.0 | 727850.0 | NaN |
| 48 | 2020-01-04 | 강원도 | 35584.0 | 30420.0 | 45265.0 | 850714.0 | 702242.0 | 727850.0 |
| 49 | 2020-01-04 | 경기도 | 102441.0 | 87763.0 | 83078.0 | 850714.0 | 702242.0 | 727850.0 |


### 1.4.2 대중 교통 자료 정리

* 사용 자료 정리
  * DM_PUBTRF_USESTF_T.dat
  * DD_AREA.dat


**1.4.2.1 DM_PUBTRF_USESTF_T.dat 자료 정리**



<pre>
<code>
skip_list = [0, 1e7, 2e7, 3e7, 4e7, 5e7, 6e7, 7e7, 8e7, 9e7, 10e7, 11e7, 12e7, 13e7, 14e7]

for idx, value in enumerate(skip_list) :
    usestf = pd.read_csv("../data/DM_PUBTRF_USESTF_T.dat", skiprows = int(value), nrows = 1e7, sep = '|', header = None)
    columns = ['년도', '년월', '운행 일자', '요일 구분', '이용자 유형 코드', '정산사 ID', '정산 지역 코드',
               '교통수단 구분 코드', '노선 ID', '정류장 ID', '시도 코드', '시군구 코드', '이용 지역 코드', '이용 인원']
    usestf.columns = columns

    del usestf['년도']
    del usestf['년월']
    del usestf['요일 구분']
    del usestf['이용자 유형 코드']
    del usestf['정산사 ID']
    del usestf['정산 지역 코드']
    del usestf['노선 ID']
    del usestf['정류장 ID']
    del usestf['시도 코드']
    del usestf['이용 지역 코드']

    usestf.rename(columns = {'시군구 코드' : '이용 지역 코드'}, inplace = True)

    usestf.to_csv("../data/DM_PUBRF_USESTF_T_" + str(idx) + ".csv", index = False)

def SD_CD_추출(x):
    x = x[:2]
    return x

USESTF_T_0 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_0.csv")
USESTF_T_0 = USESTF_T_0.astype({'이용 지역 코드' : str})
USESTF_T_0['이용 지역 코드'] = USESTF_T_0['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_1 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_1.csv")
USESTF_T_1 = USESTF_T_1.astype({'이용 지역 코드' : str})
USESTF_T_1['이용 지역 코드'] = USESTF_T_1['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_2 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_2.csv")
USESTF_T_2 = USESTF_T_2.astype({'이용 지역 코드' : str})
USESTF_T_2['이용 지역 코드'] = USESTF_T_2['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_3 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_3.csv")
USESTF_T_3 = USESTF_T_3.astype({'이용 지역 코드' : str})
USESTF_T_3['이용 지역 코드'] = USESTF_T_3['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_4 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_4.csv")
USESTF_T_4 = USESTF_T_4.astype({'이용 지역 코드' : str})
USESTF_T_4['이용 지역 코드'] = USESTF_T_4['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_5 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_5.csv")
USESTF_T_5 = USESTF_T_5.astype({'이용 지역 코드' : str})
USESTF_T_5['이용 지역 코드'] = USESTF_T_5['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_6 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_6.csv")
USESTF_T_6 = USESTF_T_6.astype({'이용 지역 코드' : str})
USESTF_T_6['이용 지역 코드'] = USESTF_T_6['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_7 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_7.csv")
USESTF_T_7 = USESTF_T_7.astype({'이용 지역 코드' : str})
USESTF_T_7['이용 지역 코드'] = USESTF_T_7['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_8 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_8.csv")
USESTF_T_8 = USESTF_T_8.astype({'이용 지역 코드' : str})
USESTF_T_8['이용 지역 코드'] = USESTF_T_8['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_9 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_9.csv")
USESTF_T_9 = USESTF_T_9.astype({'이용 지역 코드' : str})
USESTF_T_9['이용 지역 코드'] = USESTF_T_9['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_10 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_10.csv")
USESTF_T_10 = USESTF_T_10.astype({'이용 지역 코드' : str})
USESTF_T_10['이용 지역 코드'] = USESTF_T_10['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_11 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_11.csv")
USESTF_T_11 = USESTF_T_11.astype({'이용 지역 코드' : str})
USESTF_T_11['이용 지역 코드'] = USESTF_T_11['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_12 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_12.csv")
USESTF_T_12 = USESTF_T_12.astype({'이용 지역 코드' : str})
USESTF_T_12['이용 지역 코드'] = USESTF_T_12['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_13 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_13.csv")
USESTF_T_13 = USESTF_T_13.astype({'이용 지역 코드' : str})
USESTF_T_13['이용 지역 코드'] = USESTF_T_13['이용 지역 코드'].apply(SD_CD_추출)

USESTF_T_14 = pd.read_csv("../data/DM_PUBTRF_USESTF_T_14.csv")
USESTF_T_14 = USESTF_T_14.astype({'이용 지역 코드' : str})
USESTF_T_14['이용 지역 코드'] = USESTF_T_14['이용 지역 코드'].apply(SD_CD_추출)

DM_PUBTRF_USESTF_T_fin = pd.concat([USESTF_T_0, USESTF_T_1, USESTF_T_2, USESTF_T_3, USESTF_T_4, USESTF_T_5,
                                    USESTF_T_6, USESTF_T_7, USESTF_T_8, USESTF_T_9, USESTF_T_10, USESTF_T_11,
                                    USESTF_T_12, USESTF_T_13, USESTF_T_14], axis = 0)

DM_PUBTRF_USESTF_T_fin = DM_PUBTRF_USESTF_T_fin[DM_PUBTRF_USESTF_T_fin['이용 지역 코드'] != "99"]

DM_PUBTRF_USESTF_T_fin = DM_PUBTRF_USESTF_T_fin[DM_PUBTRF_USESTF_T_fin['교통수단 구분 코드'] != '~']

DM_PUBTRF_USESTF_T_fin.to_csv("../data/DM_PUBTRF_USESTF_T_fin.csv", index = False)
</code>
</pre>

<pre>
<code>
public_transport = pd.read_csv("../data/DM_PUBTRF_USESTF_T_fin.csv")
card_data_address = pd.read_csv("../data/card_data_address.csv")

public_transport.head()
card_data_address.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461936-4629d900-5cd1-11eb-9272-ee0eaa5af2dd.png)

<pre>
<code>
public_transport.columns = ['date', 'tfcmn_gb_cd', 'SD_CD', 'use_stf']

public_transport = public_transport.merge(card_data_address, how = 'left', on = 'SD_CD').drop(columns = ['SD_CD'], axis = 1)

public_transport.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105461982-58a41280-5cd1-11eb-9e05-7e2cba018608.png)

<pre>
<code>
public_transport['date'] = pd.to_datetime(public_transport['date'], format = "%Y%m%d")

public_transport = public_transport[public_transport['date'] >= pd.to_datetime('2020-01-01')]
</code>
</pre>

**1.4.2.5 모델에 사용할 변수 생성**
**1.4.2.5.1 과거 1일 지역 버스 이용 건수**

<pre>
<code>
bus_transport = public_transport[public_transport['tfcmn_gb_cd'] == 'B']

bus_transport = bus_transport[['date', 'SD_NM', 'use_stf']].rename(columns = {'SD_NM' : 'province', 'use_stf' : 'bus_use_cnt'})

# 지역별 버스 승.하차 이용 인원 합계
bus_transport = bus_transport.groupby(['date', 'province']).sum().reset_index(drop = False)

t_1_region_bus = bus_transport.copy()

t_1_region_bus['date'] = t_1_region_bus['date'] + pd.to_timedelta(1, 'day')
t_1_region_bus.rename(columns = {'bus_use_cnt' : 't_1_region_bus_use_cnt'}, inplace = True)

t_1_region_bus.head()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105462292-c0f2f400-5cd1-11eb-89ac-62f335ceed73.png)

<pre>
<code>
t_2_region_bus = bus_transport.copy()

t_2_region_bus['date'] = t_2_region_bus['date'] + pd.to_timedelta(2, 'day')
t_2_region_bus.rename(columns = {'bus_use_cnt' : 't_2_region_bus_use_cnt'}, inplace = True)

t_2_region_bus.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462347-d5cf8780-5cd1-11eb-9574-8890ddc782ab.png)

<pre>
<code>
t_3_region_bus = bus_transport.copy()

t_3_region_bus['date'] = t_3_region_bus['date'] + pd.to_timedelta(3, 'day')
t_3_region_bus.rename(columns = {'bus_use_cnt' : 't_3_region_bus_use_cnt'}, inplace = True)

t_3_region_bus.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462434-f566b000-5cd1-11eb-953e-59221dfac19c.png)

<pre>
<code>
# 전체 버스 이용 건수
bus_kor_transport = bus_transport.groupby(['date']).sum().reset_index(drop = False)

t_1_kor_bus = bus_kor_transport.copy()

t_1_kor_bus['date'] = t_1_kor_bus['date'] + pd.to_timedelta(1, 'day')
t_1_kor_bus.rename(columns = {'bus_use_cnt' : 't_1_kor_bus_use_cnt'}, inplace = True)

t_1_kor_bus.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462526-13341500-5cd2-11eb-9c6e-3c72e4e1c62f.png)

<pre>
<code>
t_2_kor_bus = bus_kor_transport.copy()

t_2_kor_bus['date'] = t_2_kor_bus['date'] + pd.to_timedelta(2, 'day')
t_2_kor_bus.rename(columns = {'bus_use_cnt' : 't_2_kor_bus_use_cnt'}, inplace = True)

t_2_kor_bus.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462594-2d6df300-5cd2-11eb-9a7f-7764eca587c5.png)

<pre>
<code>
t_3_kor_bus = bus_kor_transport.copy()

t_3_kor_bus['date'] = t_3_kor_bus['date'] + pd.to_timedelta(3, 'day')
t_3_kor_bus.rename(columns = {'bus_use_cnt' : 't_3_kor_bus_use_cnt'}, inplace = True)

t_3_kor_bus.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462648-44ace080-5cd2-11eb-80b8-daea09dfe60e.png)

<pre>
<code>
sbwy_transport = public_transport[public_transport['tfcmn_gb_cd'] == 'T']

sbwy_transport = sbwy_transport[['date', 'SD_NM', 'use_stf']].rename(columns = {'SD_NM' : 'province', 'use_stf' : 'sbwy_use_cnt'})

# 지역별 지하철 승.하차 이용 인원 합계
sbwy_transport = sbwy_transport.groupby(['date', 'province']).sum().reset_index(drop = False)

t_1_region_sbwy = sbwy_transport.copy()

t_1_region_sbwy['date'] = t_1_region_sbwy['date'] + pd.to_timedelta(1, 'day')
t_1_region_sbwy.rename(columns = {'sbwy_use_cnt' : 't_1_region_sbwy_use_cnt'}, inplace = True)

t_1_region_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462702-5bebce00-5cd2-11eb-87ed-42e46201987d.png)

<pre>
<code>
t_2_region_sbwy = sbwy_transport.copy()

t_2_region_sbwy['date'] = t_2_region_sbwy['date'] + pd.to_timedelta(2, 'day')
t_2_region_sbwy.rename(columns = {'sbwy_use_cnt' : 't_2_region_sbwy_use_cnt'}, inplace = True)

t_2_region_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462753-6e660780-5cd2-11eb-93ba-619d3c90de4f.png)

<pre>
<code>
t_3_region_sbwy = sbwy_transport.copy()

t_3_region_sbwy['date'] = t_3_region_sbwy['date'] + pd.to_timedelta(3, 'day')
t_3_region_sbwy.rename(columns = {'sbwy_use_cnt' : 't_3_region_sbwy_use_cnt'}, inplace = True)

t_3_region_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462795-82116e00-5cd2-11eb-8b7f-73f12f2f5ea9.png)

<pre>
<code>
# 전체 지하철 이용 건수
sbwy_kor_transport = sbwy_transport.groupby(['date']).sum().reset_index(drop = False)

t_1_kor_sbwy = sbwy_kor_transport.copy()

t_1_kor_sbwy['date'] = t_1_kor_sbwy['date'] + pd.to_timedelta(1, 'day')
t_1_kor_sbwy.rename(columns = {'sbwy_use_cnt' : 't_1_kor_sbwy_use_cnt'}, inplace = True)

t_1_kor_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462867-9f463c80-5cd2-11eb-98b9-e6c5aafffd38.png)

<pre>
<code>
t_2_kor_sbwy = sbwy_kor_transport.copy()

t_2_kor_sbwy['date'] = t_2_kor_sbwy['date'] + pd.to_timedelta(2, 'day')
t_2_kor_sbwy.rename(columns = {'sbwy_use_cnt' : 't_2_kor_sbwy_use_cnt'}, inplace = True)

t_2_kor_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105462928-b4bb6680-5cd2-11eb-945c-dc13e4d264cd.png)

<pre>
<code>
t_3_kor_sbwy = sbwy_kor_transport.copy()

t_3_kor_sbwy['date'] = t_3_kor_sbwy['date'] + pd.to_timedelta(3, 'day')
t_3_kor_sbwy.rename(columns = {'sbwy_use_cnt' : 't_3_kor_sbwy_use_cnt'}, inplace = True)

t_3_kor_sbwy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463010-cd2b8100-5cd2-11eb-86fe-1b32efe59e3d.png)

<pre>
<code>
public_transport_data = public_transport[['date', 'SD_NM']].drop_duplicates().rename(columns = {'SD_NM' : 'province'}).reset_index(drop = True)

# 버스
public_transport_data = public_transport_data.merge(t_1_region_bus, how = 'left', on = ['date', 'province'])
public_transport_data = public_transport_data.merge(t_2_region_bus, how = 'left', on = ['date', 'province'])
public_transport_data = public_transport_data.merge(t_3_region_bus, how = 'left', on = ['date', 'province'])

public_transport_data = public_transport_data.merge(t_1_kor_bus, how = 'left', on = ['date'])
public_transport_data = public_transport_data.merge(t_2_kor_bus, how = 'left', on = ['date'])
public_transport_data = public_transport_data.merge(t_3_kor_bus, how = 'left', on = ['date'])

# 지하철
public_transport_data = public_transport_data.merge(t_1_region_sbwy, how = 'left', on = ['date', 'province'])
public_transport_data = public_transport_data.merge(t_2_region_sbwy, how = 'left', on = ['date', 'province'])
public_transport_data = public_transport_data.merge(t_3_region_sbwy, how = 'left', on = ['date', 'province'])

public_transport_data = public_transport_data.merge(t_1_kor_sbwy, how = 'left', on = ['date'])
public_transport_data = public_transport_data.merge(t_2_kor_sbwy, how = 'left', on = ['date'])
public_transport_data = public_transport_data.merge(t_3_kor_sbwy, how = 'left', on = ['date'])

public_transport_data.head(55)</code>
</pre>

| date | province | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | t_3_region_bus_use_cnt | t_1_kor_bus_use_cnt | t_2_kor_bus_use_cnt | t_3_kor_bus_use_cnt | t_1_region_sbwy_use_cnt | t_2_region_sbwy_use_cnt | t_3_region_sbwy_use_cnt | t_1_kor_sbwy_use_cnt | t_2_kor_sbwy_use_cnt | t_3_kor_sbwy_use_cnt |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 1 | 2020-01-01 | 부산 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2020-01-01 | 대구 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | 2020-01-01 | 인천 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | 2020-01-01 | 광주 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 5 | 2020-01-01 | 대전 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 6 | 2020-01-01 | 울산 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 7 | 2020-01-01 | 세종 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 8 | 2020-01-01 | 경기도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 9 | 2020-01-01 | 강원도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 10 | 2020-01-01 | 충청북도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 11 | 2020-01-01 | 충청남도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 12 | 2020-01-01 | 전라북도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 13 | 2020-01-01 | 전라남도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 14 | 2020-01-01 | 경상북도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 15 | 2020-01-01 | 경상남도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 16 | 2020-01-01 | 제주도 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 17 | 2020-01-02 | 부산 | 346063.0 | NaN | NaN | 3536364.0 | NaN | NaN | 245624.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 18 | 2020-01-02 | 대전 | 99517.0 | NaN | NaN | 3536364.0 | NaN | NaN | 24033.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 19 | 2020-01-02 | 울산 | 62721.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 20 | 2020-01-02 | 경기도 | 984292.0 | NaN | NaN | 3536364.0 | NaN | NaN | 377304.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 21 | 2020-01-02 | 강원도 | 43348.0 | NaN | NaN | 3536364.0 | NaN | NaN | 2796.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 22 | 2020-01-02 | 충청북도 | 51789.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 23 | 2020-01-02 | 충청남도 | 72206.0 | NaN | NaN | 3536364.0 | NaN | NaN | 15281.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 24 | 2020-01-02 | 전라북도 | 52072.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 25 | 2020-01-02 | 경상북도 | 76116.0 | NaN | NaN | 3536364.0 | NaN | NaN | 4417.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 26 | 2020-01-02 | 경상남도 | 136149.0 | NaN | NaN | 3536364.0 | NaN | NaN | 28054.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 27 | 2020-01-02 | 서울 | 1045026.0 | NaN | NaN | 3536364.0 | NaN | NaN | 1163233.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 28 | 2020-01-02 | 대구 | 143151.0 | NaN | NaN | 3536364.0 | NaN | NaN | 107946.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 29 | 2020-01-02 | 인천 | 221820.0 | NaN | NaN | 3536364.0 | NaN | NaN | 161234.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 30 | 2020-01-02 | 광주 | 87855.0 | NaN | NaN | 3536364.0 | NaN | NaN | 11050.0 | NaN | NaN | 2140972.0 | NaN | NaN |
| 31 | 2020-01-02 | 세종 | 13142.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 32 | 2020-01-02 | 전라남도 | 52500.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 33 | 2020-01-02 | 제주도 | 48597.0 | NaN | NaN | 3536364.0 | NaN | NaN | NaN | NaN | NaN | 2140972.0 | NaN | NaN |
| 34 | 2020-01-04 | 서울 | 2078547.0 | 1970850.0 | 1045026.0 | 7112297.0 | 6744303.0 | 3536364.0 | 2209013.0 | 2083537.0 | 1163233.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 35 | 2020-01-04 | 부산 | 610772.0 | 582340.0 | 346063.0 | 7112297.0 | 6744303.0 | 3536364.0 | 405037.0 | 381583.0 | 245624.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 36 | 2020-01-04 | 대구 | 283531.0 | 267554.0 | 143151.0 | 7112297.0 | 6744303.0 | 3536364.0 | 197532.0 | 184045.0 | 107946.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 37 | 2020-01-04 | 인천 | 445096.0 | 423963.0 | 221820.0 | 7112297.0 | 6744303.0 | 3536364.0 | 293429.0 | 279698.0 | 161234.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 38 | 2020-01-04 | 광주 | 174208.0 | 167922.0 | 87855.0 | 7112297.0 | 6744303.0 | 3536364.0 | 21271.0 | 18982.0 | 11050.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 39 | 2020-01-04 | 대전 | 200719.0 | 186734.0 | 99517.0 | 7112297.0 | 6744303.0 | 3536364.0 | 48200.0 | 43780.0 | 24033.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 40 | 2020-01-04 | 울산 | 127111.0 | 117015.0 | 62721.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 41 | 2020-01-04 | 세종 | 31312.0 | 28701.0 | 13142.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 42 | 2020-01-04 | 경기도 | 2133638.0 | 2019997.0 | 984292.0 | 7112297.0 | 6744303.0 | 3536364.0 | 782462.0 | 737916.0 | 377304.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 43 | 2020-01-04 | 강원도 | 84490.0 | 81675.0 | 43348.0 | 7112297.0 | 6744303.0 | 3536364.0 | 3740.0 | 3035.0 | 2796.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 44 | 2020-01-04 | 충청북도 | 107107.0 | 98753.0 | 51789.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 45 | 2020-01-04 | 충청남도 | 143292.0 | 134641.0 | 72206.0 | 7112297.0 | 6744303.0 | 3536364.0 | 20792.0 | 17102.0 | 15281.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 46 | 2020-01-04 | 전라북도 | 104718.0 | 99696.0 | 52072.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 47 | 2020-01-04 | 전라남도 | 96548.0 | 94438.0 | 52500.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 48 | 2020-01-04 | 경상북도 | 142967.0 | 137620.0 | 76116.0 | 7112297.0 | 6744303.0 | 3536364.0 | 8891.0 | 8162.0 | 4417.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 49 | 2020-01-04 | 경상남도 | 270887.0 | 256394.0 | 136149.0 | 7112297.0 | 6744303.0 | 3536364.0 | 36708.0 | 34306.0 | 28054.0 | 4027075.0 | 3792146.0 | 2140972.0 |
| 50 | 2020-01-04 | 제주도 | 77354.0 | 76010.0 | 48597.0 | 7112297.0 | 6744303.0 | 3536364.0 | NaN | NaN | NaN | 4027075.0 | 3792146.0 | 2140972.0 |
| 51 | 2020-01-05 | 서울 | 1589084.0 | 2078547.0 | 1970850.0 | 5444096.0 | 7112297.0 | 6744303.0 | 1713889.0 | 2209013.0 | 2083537.0 | 3195983.0 | 4027075.0 | 3792146.0 |
| 52 | 2020-01-05 | 부산 | 504552.0 | 610772.0 | 582340.0 | 5444096.0 | 7112297.0 | 6744303.0 | 340603.0 | 405037.0 | 381583.0 | 3195983.0 | 4027075.0 | 3792146.0 |
| 53 | 2020-01-05 | 대구 | 229248.0 | 283531.0 | 267554.0 | 5444096.0 | 7112297.0 | 6744303.0 | 170699.0 | 197532.0 | 184045.0 | 3195983.0 | 4027075.0 | 3792146.0 |
| 54 | 2020-01-05 | 인천 | 341299.0 | 445096.0 | 423963.0 | 5444096.0 | 7112297.0 | 6744303.0 | 232931.0 | 293429.0 | 279698.0 | 3195983.0 | 4027075.0 | 3792146.0 |



### 1.4.3 정류장 수 / 시가화 면적 / 지역 공급도

**1.4.3.1 DM_STTN_SUPRT_T.dat 자료 정리**

<pre>
<code>
dm_sttn_suprt_t = pd.read_csv("../data/model/DM_STTN_SUPRT_T.dat", sep = '|', header = None )
dm_sttn_suprt_t.columns = ['YYYY', 'YYYYMM', 'OPRAT_DATE', 'WEEK_GB', 'SD_CD', 'SGG_CD', 'STTN_CNT', 'BLUP_AREA', 'SUPRT']
dm_sttn_suprt_t.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463227-14b20d00-5cd3-11eb-9fb8-f1ce16d122df.png)

**1.4.3.2 2020년 자료만 추출**

<pre>
<code>
dm_sttn_suprt_t = dm_sttn_suprt_t[dm_sttn_suprt_t['YYYY'] == 2020]
</code>
</pre>

**1.4.3.3 자료 병합 - 지역 자료 병합**

<pre>
<code>
dm_sttn_suprt_t = dm_sttn_suprt_t[['OPRAT_DATE', 'SD_CD', 'STTN_CNT', 'BLUP_AREA', 'SUPRT']]

dm_sttn_suprt_t = dm_sttn_suprt_t.merge(card_data_address, how = 'left', on = 'SD_CD').drop(columns = ['SD_CD'], axis = 1)[['OPRAT_DATE', 'SD_NM', 'STTN_CNT', 'BLUP_AREA', 'SUPRT']].rename(columns = {'OPRAT_DATE' : 'date', 'SD_NM' : 'province'})

dm_sttn_suprt_t.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463294-327f7200-5cd3-11eb-99ff-43e142f07601.png)

<pre>
<code>
dm_sttn_suprt_t['date'] = pd.to_datetime(dm_sttn_suprt_t['date'], format = "%Y%m%d")

dm_sttn_suprt_t = dm_sttn_suprt_t.groupby(['date', 'province']).sum().reset_index(drop = False)
dm_sttn_suprt_t['date'] = dm_sttn_suprt_t['date'] + pd.to_timedelta(1, 'day')

dm_sttn_suprt_t.rename(columns = {'STTN_CNT' : 't_1_region_sttn_cnt', 'BLUP_AREA' : 't_1_region_blup_area', 'SUPRT' : 't_1_region_suprt'}, inplace = True)

dm_sttn_suprt_t.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463339-44611500-5cd3-11eb-9db3-08ae0c6e3bfb.png)


### 1.4.4 코로나 자료

**1.4.4.1 Patientinfo.csv 자료 정리**

<pre>
<code>
corona = pd.read_csv("../data/PatientInfo.csv")

corona = corona[['confirmed_date', 'province', 'city', 'sex', 'age']]

corona['num_of_people'] = 1

corona = corona.groupby(['confirmed_date', 'province', 'city', 'sex', 'age']).sum().reset_index(drop = False)

corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463434-635fa700-5cd3-11eb-89c8-927cdadf8a4d.png)


<pre>
<code>
corona = corona[['confirmed_date', 'province', 'num_of_people']].rename(columns = {'confirmed_date' : 'date', 'num_of_people' : 'confirmed_people'})

corona['date'] = pd.to_datetime(corona['date'], format = "%Y-%m-%d")

corona = corona.groupby(['date', 'province']).sum().reset_index(drop = False)

corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463501-7c685800-5cd3-11eb-9d60-83760c95d50b.png)

<pre>
<code>
t_1_corona = corona.copy()

t_1_corona['date'] = t_1_corona['date'] + pd.to_timedelta(1, 'day')
t_1_corona.rename(columns = {'confirmed_people' : 't_1_region_confirmed_people'}, inplace = True)

t_1_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463549-930eaf00-5cd3-11eb-94e8-efd6338e1774.png)

<pre>
<code>
t_2_corona = corona.copy()

t_2_corona['date'] = t_2_corona['date'] + pd.to_timedelta(2, 'day')
t_2_corona.rename(columns = {'confirmed_people' : 't_2_region_confirmed_people'}, inplace = True)

t_2_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463601-a588e880-5cd3-11eb-9e5b-10528bd58e10.png)

<pre>
<code>
t_3_corona = corona.copy()

t_3_corona['date'] = t_3_corona['date'] + pd.to_timedelta(3, 'day')
t_3_corona.rename(columns = {'confirmed_people' : 't_3_region_confirmed_people'}, inplace = True)

t_3_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463662-bb96a900-5cd3-11eb-8d53-e8ca0740f889.png)

<pre>
<code>
# 코로나 전체 확진자 수 합계
kor_corona = corona.groupby(['date']).sum().reset_index(drop = False)

t_1_kor_corona = kor_corona.copy()

t_1_kor_corona['date'] = t_1_kor_corona['date'] + pd.to_timedelta(1, 'day')
t_1_kor_corona.rename(columns = {'confirmed_people' : 't_1_kor_confirmed_people'}, inplace = True)

t_1_kor_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463711-cf420f80-5cd3-11eb-87c6-98411fe92d82.png)

<pre>
<code>
t_2_kor_corona = kor_corona.copy()

t_2_kor_corona['date'] = t_2_kor_corona['date'] + pd.to_timedelta(2, 'day')
t_2_kor_corona.rename(columns = {'confirmed_people' : 't_2_kor_confirmed_people'}, inplace = True)

t_2_kor_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463771-e680fd00-5cd3-11eb-8338-f27ca4018980.png)

<pre>
<code>
t_3_kor_corona = kor_corona.copy()

t_3_kor_corona['date'] = t_3_kor_corona['date'] + pd.to_timedelta(3, 'day')
t_3_kor_corona.rename(columns = {'confirmed_people' : 't_3_kor_confirmed_people'}, inplace = True)

t_3_kor_corona.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105463838-fa2c6380-5cd3-11eb-8bcd-5ee287b816ce.png)

**1.4.4.4 코로나 자료 - 모델 데이터 형식으로 병합 과정**

1.4.4.4.1 코로나 상승 및 하락 구간 변수 추가 생성

<pre>
<code>
corona_data = public_transport[['date', 'SD_NM']].drop_duplicates().rename(columns = {'SD_NM' : 'province'}).reset_index(drop = True)

corona_data = corona_data.merge(t_1_corona, how = 'left', on = ['date', 'province'])
corona_data = corona_data.merge(t_2_corona, how = 'left', on = ['date', 'province'])
corona_data = corona_data.merge(t_3_corona, how = 'left', on = ['date', 'province'])

corona_data = corona_data.merge(t_1_kor_corona, how = 'left', on = ['date'])
corona_data = corona_data.merge(t_2_kor_corona, how = 'left', on = ['date'])
corona_data = corona_data.merge(t_3_kor_corona, how = 'left', on = ['date'])

index1 = (corona_data['date'] >= pd.to_datetime('2020-02-17')) <= pd.to_datetime('2020-03-05'))
index2 = (corona_data['date'] >= pd.to_datetime('2020-03-16')) <= pd.to_datetime('2020-03-20'))
index3 = (corona_data['date'] >= pd.to_datetime('2020-03-24')) <= pd.to_datetime('2020-03-31'))
index4 = (corona_data['date'] >= pd.to_datetime('2020-05-05')) <= pd.to_datetime('2020-05-09'))
index5 = (corona_data['date'] >= pd.to_datetime('2020-05-18')) <= pd.to_datetime('2020-05-27'))

index = index1 | index2 | index3 | index4 | index5

corona_data['corona_section'] = np.where(index, 1, 0)

corona_data = corona_data.fillna(0)

corona_data.head()
</code>
</pre>

| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 |
| 1 | 2020-01-01 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 |
| 2 | 2020-01-01 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 |
| 3 | 2020-01-01 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 |
| 4 | 2020-01-01 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 |


### 1.4.5 Target 변수 자료

**1.4.5.1 DM_USESTF_SMY.dat 자료 정리**


<pre>
<code>
dm_usestf_smy = pd.read_csv("../data/model/DM_USESTF_SMY.dat", sep = '|', header = None )
dm_usestf_smy.columns = ['OPRAT_DATE', 'SD_CD', 'SGG_CD', 'USE_STFC']

dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648378-7601f800-5eee-11eb-8160-0edad96d1bd2.png)

1.4.5.2 자료 병합 - 지역 자료 병합

<pre>
<code>
dm_usestf_smy = dm_usestf_smy.merge(card_data_address, how = 'left', on = 'SD_CD').drop(columns = ['SD_CD', 'SGG_CD'], axis = 1)[['OPRAT_DATE', 'SD_NM', 'USE_STFC']].rename(columns = {'OPRAT_DATE' : 'date', 'SD_NM' : 'province', 'USE_STFC' : 'target'})

dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648429-a5b10000-5eee-11eb-9da2-7025dab4d9d2.png)

<pre>
<code>
dm_usestf_smy['date'] = pd.to_datetime(dm_usestf_smy['date'], format = "%Y%m%d")
dm_usestf_smy = dm_usestf_smy[dm_usestf_smy['date'] >= pd.to_datetime('2020-01-01')].reset_index(drop = True)

dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648462-e01a9d00-5eee-11eb-9399-5ba257e5297d.png)

<pre>
<code>
dm_usestf_smy = dm_usestf_smy.groupby(['date', 'province']).sum().reset_index(drop = False)

dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648475-faed1180-5eee-11eb-991d-e2d71649b13a.png)

<pre>
<code>
model_data = corona_data.merge(public_transport_data, how = 'left', on = ['date', 'province'])

model_data = model_data.merge(trn_data, how = 'left', on = ['date', 'province'])

model_data = model_data.merge(dm_sttn_suprt_t, how = 'left', on = ['date', 'province'])

model_data.head()
</code>
</pre>

| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | ... | t_3_kor_sbwy_use_cnt | t_1_region_trn_use_cnt | t_2_region_trn_use_cnt | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 1 | 2020-01-01 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2020-01-01 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | 2020-01-01 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 4 | 2020-01-01 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |



1.4.6.2 주말 및 공휴일 변수 생성

<pre>
<code>
# 주말 변수
def weekday_find(x) :
    x = x.weekday()
    return x

model_data['weekday'] = model_data['date'].apply(weekday_find)
model_data['weekday'] = np.where(model_data['weekday'].isin([5, 6]), 1, 0)

# 공휴일 변수
holiday_index1 = (model_data['date'] >= pd.to_datetime('2020-01-24')) <= pd.to_datetime('2020-01-27'))
holiday_index2 = model_data['date'] == pd.to_datetime('2020-03-01')
holiday_index3 = model_data['date'] == pd.to_datetime('2020-04-15')
holiday_index4 = model_data['date'] == pd.to_datetime('2020-04-30')
holiday_index5 = model_data['date'] == pd.to_datetime('2020-05-05')

holiday_index = holiday_index1 | holiday_index2 | holiday_index3 | holiday_index4 | holiday_index5
model_data['holiday'] = np.where(holiday_index, 1, 0)

model_data.head()
</code>
</pre>

| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | ... | t_2_region_trn_use_cnt | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | weekday | holiday |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 |
| 1 | 2020-01-01 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 |
| 2 | 2020-01-01 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 |
| 3 | 2020-01-01 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 |
| 4 | 2020-01-01 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 |



1.4.6.3 Target 자료 병합


<pre>
<code>
model_data = model_data.merge(dm_usestf_smy, how = 'left', on = ['date', 'province'])

model_data.head()
</code>
</pre>

| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | ... | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | weekday | holiday | target |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 2209476 |
| 1 | 2020-01-01 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 591687 |
| 2 | 2020-01-01 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 252025 |
| 3 | 2020-01-01 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 383054 |
| 4 | 2020-01-01 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 99719 |


| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | ... | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | weekday | holiday | target |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-01 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 2209476 |
| 1 | 2020-01-01 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 591687 |
| 2 | 2020-01-01 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 252025 |
| 3 | 2020-01-01 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 383054 |
| 4 | 2020-01-01 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | NaN | ... | NaN | NaN | NaN | NaN | NaN | NaN | NaN | 0 | 0 | 99719 |


1.4.6.4 결측치 제거

  * t시점을 예측하기 위해 t-1 ~ t-3 시점까지 자료를 구성
  * 주어진 자료가 2020-01-01 ~ 2020-05-31까지이므로 2020-01-04 이후의 자료를 모델링 자료로 사용


<pre>
<code>

model_data = model_data[model_data['date'] >= pd.to_datetime('2020-01-04')]

model_data.head()
</code>
</pre>

| date | province | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | ... | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | weekday | holiday | target |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 34 | 2020-01-04 | 서울 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 2078547.0 | ... | 172600.0 | 850714.0 | 702242.0 | 727850.0 | 21330.0 | 362.0 | 1485.51 | 1 | 0 | 3303449 |
| 35 | 2020-01-04 | 부산 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 610772.0 | ... | 61383.0 | 850714.0 | 702242.0 | 727850.0 | 8082.0 | 232.0 | 651.55 | 1 | 0 | 845155 |
| 36 | 2020-01-04 | 대구 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 283531.0 | ... | 60398.0 | 850714.0 | 702242.0 | 727850.0 | 3027.0 | 181.0 | 143.71 | 1 | 0 | 401506 |
| 37 | 2020-01-04 | 인천 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 445096.0 | ... | 1399.0 | 850714.0 | 702242.0 | 727850.0 | 5865.0 | 202.0 | 556.33 | 1 | 0 | 574230 |
| 38 | 2020-01-04 | 광주 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 174208.0 | ... | 14157.0 | 850714.0 | 702242.0 | 727850.0 | 2122.0 | 106.0 | 101.44 | 1 | 0 | 148480 |

<pre>
<code>
# 지하철 및 여객이 없는 지역이 있으므로 해당 값은 0으로 대체
model_data = model_data.fillna(0)

model_data.isnull().sum()
</code>
</pre>


date                           0

province                       0

t_1_region_confirmed_people    0

t_2_region_confirmed_people    0

t_3_region_confirmed_people    0

t_1_kor_confirmed_people       0

t_2_kor_confirmed_people       0

t_3_kor_confirmed_people       0

corona_section                 0

t_1_region_bus_use_cnt         0

t_2_region_bus_use_cnt         0

t_3_region_bus_use_cnt         0

t_1_kor_bus_use_cnt            0

t_2_kor_bus_use_cnt            0

t_3_kor_bus_use_cnt            0

t_1_region_sbwy_use_cnt        0

t_2_region_sbwy_use_cnt        0

t_3_region_sbwy_use_cnt        0

t_1_kor_sbwy_use_cnt           0

t_2_kor_sbwy_use_cnt           0

t_3_kor_sbwy_use_cnt           0

t_1_region_trn_use_cnt         0

t_2_region_trn_use_cnt         0

t_3_region_trn_use_cnt         0

t_1_kor_trn_use_cnt            0

t_2_kor_trn_use_cnt            0

t_3_kor_trn_use_cnt            0

t_1_region_sttn_cnt            0

t_1_region_blup_area           0

t_1_region_suprt               0

weekday                        0

holiday                        0

target                         0

dtype: int64


## 2. 모델링

### 2.1 자료 전처리

  * 지역 변수를 dummy화 시킬 때, LightGBM Catboost 등에서 한글 변수가 들어가면 안 됨


<pre>
<code>
model_data['province'] = np.where(model_data['province'] == '서울', 'SE', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '부산', 'BS', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '대구', 'DG', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '인천', 'IC', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '광주', 'GJ', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '대전', 'DJ', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '울산', 'US', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '세종', 'SJ', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '경기도', 'KK', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '강원도', 'KW', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '충청북도', 'CB', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '충청남도', 'CN', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '전라북도', 'JB', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '전라남도', 'JN', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '경상북도', 'GB', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '경상남도', 'GN', model_data['province'])
model_data['province'] = np.where(model_data['province'] == '제주도', 'JJ', model_data['province'])
</code>
</pre>

### 2.2 훈련 및 검증 자료

* Train : 2020-01-04 ~ 2020-04-30
* Test : 2020-05-01 ~ 2020-05-31


<pre>
<code>
model_data = model_data.sort_values('date').reset_index(drop = True)
model_data.reset_index(drop = True, inplace = True)

train_index = (model_data['date'] < pd.to_datetime('2020-05-01'))
test_index = (model_data['date'] >= pd.to_datetime('2020-05-01'))
</code>
</pre>

**2.2.1 모델 그림 그리기 자료 구성**

<pre>
<code>
model_data1 = model_data.copy()

refer_test = model_data1[test_index][['date', 'province', 'target']].reset_index(drop = True)

refer_test.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648685-13116080-5ef0-11eb-9951-6e0f42462440.png)

**2.2.2 Object 변수들에 대한 dummy화**


<pre>
<code>
model_data = pd.get_dummies(model_data)
</code>
</pre>

**2.2.3 훈련 및 검증 자료 분류**

<pre>
<code>
train_data = model_data[train_index]
test_data = model_data[test_index]
</code>
</pre>

<pre>
<code>
train_data.head()
</code>
</pre>

| date | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | ... | province_GN | province_IC | province_JB | province_JJ | province_JN | province_KK | province_KW | province_SE | province_SJ | province_US |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 0 | 2020-01-04 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 2078547.0 | 1970850.0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 2020-01-04 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 77354.0 | 76010.0 | ... | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 2020-01-04 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 270887.0 | 256394.0 | ... | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 2020-01-04 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 142967.0 | 137620.0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 2020-01-04 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 96548.0 | 94438.0 | ... | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |


<pre>
<code>
test_data.head()
</code>
</pre>

| date | t_1_region_confirmed_people | t_2_region_confirmed_people | t_3_region_confirmed_people | t_1_kor_confirmed_people | t_2_kor_confirmed_people | t_3_kor_confirmed_people | corona_section | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | ... | province_GN | province_IC | province_JB | province_JJ | province_JN | province_KK | province_KW | province_SE | province_SJ | province_US |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 2006 | 2020-05-01 | 0.0 | 0.0 | 0.0 | 2.0 | 1.0 | 6.0 | 0 | 142268.0 | 210967.0 | ... | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2007 | 2020-05-01 | 1.0 | 0.0 | 0.0 | 2.0 | 1.0 | 6.0 | 0 | 68320.0 | 93337.0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2008 | 2020-05-01 | 0.0 | 0.0 | 0.0 | 2.0 | 1.0 | 6.0 | 0 | 58155.0 | 81185.0 | ... | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 2009 | 2020-05-01 | 0.0 | 0.0 | 0.0 | 2.0 | 1.0 | 6.0 | 0 | 57696.0 | 89136.0 | ... | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2010 | 2020-05-01 | 0.0 | 0.0 | 1.0 | 2.0 | 1.0 | 6.0 | 0 | 75317.0 | 107928.0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

**2.2.4 필요 없는 변수 제거**

<pre>
<code>
del train_data['date']
del test_data['date']
</code>
</pre>

**2.2.5 모델에 필요한 자료 형식 구축**

<pre>
<code>
X_train = train_data.drop(['target'], axis = 1)
y_train = train_data['target']

X_test = test_data.drop(['target'], axis = 1)
y_test = test_data['target']

df = pd.concat([X_train, y_train], axis = 1).reset_index(drop = True)
</code>
</pre>

## 2.3 Random Forest

**2.3.1 평가 지표**

<pre>
<code>
def MAE(y_true, y_pred): 
    return np.mean(np.abs((y_true - y_pred)))</code>
</pre>

**2.3.2 Model Tuning - Bayesian Optimization**

2.3.2.1 Random Foreset Parameter setting


<pre>
<code>
rf_param_bounds = {'n_estimators': (100, 1000), # 결정 트리의 개수
                   'max_depth': (3, 10), # 트리의 깊이
                   'min_samples_leaf': (3, 10), # 리프노드가 되기 위한 최소한의 샘플 데이터 수
                   'min_samples_split': (2, 10) # 노드를 분할하기 위한 최소한의 데이터 수
                  }
</code>
</pre>

2.3.2.2 Bayesian Optimization 적용을 위한 함수 구현

<pre>
<code>
def rf_hyper_param(n_estimators, max_depth, min_samples_leaf, min_samples_split, df = df, n_splits = 10):
    
    cv = KFold(n_splits = n_splits, shuffle = True, random_state = 123)
    
    mae_res = []
    
    for i, (idx_train, idx_test) in enumerate(cv.split(df)) :
        df_train = df.iloc[idx_train]
        df_test = df.iloc[idx_test]
        
        df_train_X = df_train.drop('target', axis=1)
        df_train_y = df_train.target

        df_test_X = df_test.drop('target', axis=1)
        df_test_y = df_test.target
    
        n_estimators = int(n_estimators)
        max_depth = int(max_depth)
        min_samples_leaf = int(min_samples_leaf)
        min_samples_split = int(min_samples_split)
    
        clf = RandomForestRegressor(n_estimators = n_estimators, max_depth = max_depth, min_samples_leaf = min_samples_leaf, min_samples_split = min_samples_split, random_state = 123)
        clf.fit(df_train_X, df_train_y)

        rf_pred_after_optim = clf.predict(df_test_X).round(0)
        temp = MAE(df_test_y, rf_pred_after_optim)
    
        mae_res.append(temp)
    
    return -np.mean(mae_res)
</code>
</pre>

2.3.2.3 Bayesian Optimization 적용

<pre>
<code>
rf_optimizer = BayesianOptimization(f = rf_hyper_param, pbounds = rf_param_bounds, random_state = 123)
rf_optimizer.maximize(init_points = 5, n_iter = 50)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648851-02adb580-5ef1-11eb-8c27-3d2ebc285968.png)
![](https://user-images.githubusercontent.com/38639197/105648860-0d684a80-5ef1-11eb-8ebe-1eb5c46c0d8f.png)

**2.4.3 최종 Paramter 선정 후 모델 적용**

<pre>
<code>
gbm_bayes_params = gbm_optimizer.max['params']

Bayes_GBM = GradientBoostingRegressor(learning_rate = gbm_bayes_params['learning_rate'],
                                      n_estimators = int(gbm_bayes_params['n_estimators']), 
                                      max_depth = int(gbm_bayes_params['max_depth']), 
                                      min_samples_leaf = int(gbm_bayes_params['min_samples_leaf']), 
                                      min_samples_split = int(gbm_bayes_params['min_samples_split']),
                                      random_state = 123)

Bayes_GBM.fit(X_train, y_train)
</code>
</pre>

GradientBoostingRegressor(learning_rate=0.06210153974840912, max_depth=4,

                          min_samples_leaf=4, min_samples_split=5,

                          n_estimators=683, random_state=123)


**2.4.4 Test 데이터에 대한 MAE 확인**


<pre>
<code>

gbm_pred_after_optim = Bayes_GBM.predict(X_test).round(0)
gbm_mae_after_optim = MAE(y_test, gbm_pred_after_optim)

print("Bayesian optimization MAE : %.4f" % gbm_mae_after_optim)

</code>
</pre>

Bayesian optimization MAE : 30584.2429

**2.4.5 모델 저장 및 결과 값 저장**


<pre>
<code>
joblib.dump(Bayes_GBM, '../model/Bayes_GBM.pkl') # Bayes_GBM = joblib.load('../model/Bayes_GBM.pkl')
</code>
</pre>


['../model/Bayes_GBM.pkl']

<pre>
<code>
refer_test['gbm_pred'] = gbm_pred_after_optim
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105648974-8cf61980-5ef1-11eb-8257-187b7215b772.png)

### 2.5 XGBoost

**2.5.1 평가 지표**

<pre>
<code>
def MAE(y_true, y_pred): 
    return np.mean(np.abs((y_true - y_pred)))
</code>
</pre>


**2.5.2 Model Tuning - Bayesian Optimization**

2.5.2.1 XGBoost Parameter setting

<pre>
<code>
xgb_param_bounds = {'learning_rate' : (0.001, 0.1), # 학습률
                    'n_estimators': (100, 1000), # 결정 트리의 개수
                    'max_depth': (3, 8), # 트리의 깊이
                    'subsample': (0.4, 1.0),
                    'gamma' : (0, 3)
                   }</code>
</pre>


2.5.2.2 Bayesian Optimization 적용을 위한 함수 구현

<pre>
<code>
def xgb_hyper_param(learning_rate, n_estimators, max_depth, subsample, gamma, df = df, n_splits = 10):
    
    cv = KFold(n_splits = n_splits, shuffle = True, random_state = 123)
    
    mae_res = []
    
    for i, (idx_train, idx_test) in enumerate(cv.split(df)) :
        df_train = df.iloc[idx_train]
        df_test = df.iloc[idx_test]
        
        df_train_X = df_train.drop('target', axis=1)
        df_train_y = df_train.target

        df_test_X = df_test.drop('target', axis=1)
        df_test_y = df_test.target
    
        n_estimators = int(n_estimators)
        max_depth = int(max_depth)

        clf = xgb.XGBRegressor(learning_rate = learning_rate, n_estimators = n_estimators, max_depth = max_depth, subsample = subsample, gamma = gamma, n_jobs = 8, random_state = 123)

        clf.fit(df_train_X, df_train_y)

        xgb_pred_after_optim = clf.predict(df_test_X).round(0)
        temp = MAE(df_test_y, xgb_pred_after_optim)
    
        mae_res.append(temp)
    
    return -np.mean(mae_res)
</code>
</pre>

2.5.2.3 Bayesian Optimization 적용

<pre>
<code>
xgb_optimizer = BayesianOptimization(f = xgb_hyper_param, pbounds = xgb_param_bounds, random_state = 123)
xgb_optimizer.maximize(init_points = 5, n_iter = 50)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649056-f6762800-5ef1-11eb-86a8-b00077a9ed33.png)
![](https://user-images.githubusercontent.com/38639197/105649073-0130bd00-5ef2-11eb-9540-728329c901d8.png)


**2.5.3 최종 Paramter 선정 후 모델 적용**

<pre>
<code>
xgb_bayes_params = xgb_optimizer.max['params']

Bayes_XGB = xgb.XGBRegressor(learning_rate = xgb_bayes_params['learning_rate'], 
                             n_estimators = int(xgb_bayes_params['n_estimators']), 
                             max_depth = int(xgb_bayes_params['max_depth']), 
                             subsample = xgb_bayes_params['subsample'], 
                             gamma = xgb_bayes_params['gamma'], 
                             n_jobs = 8,
                             random_state = 123)

Bayes_XGB.fit(X_train, y_train)
</code>
</pre>

XGBRegressor(base_score=0.5, booster=None, colsample_bylevel=1,

             colsample_bynode=1, colsample_bytree=1, gamma=1.0379797303919394,

             gpu_id=-1, importance_type='gain', interaction_constraints=None,

             learning_rate=0.09497593592836273, max_delta_step=0, max_depth=4,

             min_child_weight=1, missing=nan, monotone_constraints=None,

             n_estimators=537, n_jobs=8, num_parallel_tree=1, random_state=123,

             reg_alpha=0, reg_lambda=1, scale_pos_weight=1,

             subsample=0.6830894680354148, tree_method=None,

             validate_parameters=False, verbosity=None)


**2.5.4 Test 데이터에 대한 MAE 확인**

<pre>
<code>
xgb_pred_after_optim = Bayes_XGB.predict(X_test).round(0)
xgb_mae_after_optim = MAE(y_test, xgb_pred_after_optim)

print("Bayesian optimization MAE : %.4f" % xgb_mae_after_optim)
</code>
</pre>

Bayesian optimization MAE : 28204.4004

**2.5.5 모델 저장 및 결과 값 저장**

<pre>
<code>
joblib.dump(Bayes_XGB, '../model/Bayes_XGB.pkl') # Bayes_XGB = joblib.load('../model/Bayes_XGB.pkl')
</code>
</pre>


['../model/Bayes_XGB.pkl']

<pre>
<code>
refer_test['xgb_pred'] = xgb_pred_after_optim
</code>
</pre>

<pre>
<code>
refer_test.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649194-861bd680-5ef2-11eb-920f-f0465ea1a15e.png)


### 2.6 Light GBM

**2.6.1 평가 지표**


<pre>
<code>
def MAE(y_true, y_pred): 
    return np.mean(np.abs((y_true - y_pred)))
</code>
</pre>

**2.6.2 Model Tuning - Bayesian Optimization**

2.6.2.1 Light GBM Parameter setting

<pre>
<code>
lgb_param_bounds = {'learning_rate' : (0.001, 0.1), # 학습률
                    'n_estimators':  (100, 1000), # 결정 트리의 개수
                    'max_depth': (2, 10), # 트리의 깊이
                    'subsample': (0.4, 1),
                    'reg_alpha': (0, 1),
                    'reg_lambda': (0, 1),
                    'colsample_bytree': (0.3, 1)
                   }
</code>
</pre>

2.6.2.2 Bayesian Optimization 적용을 위한 함수 구현

<pre>
<code>
def lgb_hyper_param(learning_rate, n_estimators, max_depth, subsample, reg_alpha, reg_lambda, colsample_bytree, df = df, n_splits = 10):
    
    cv = KFold(n_splits = n_splits, shuffle = True, random_state = 123)
    
    mae_res = []
    
    for i, (idx_train, idx_test) in enumerate(cv.split(df)) :
        df_train = df.iloc[idx_train]
        df_test = df.iloc[idx_test]
        
        df_train_X = df_train.drop('target', axis=1)
        df_train_y = df_train.target

        df_test_X = df_test.drop('target', axis=1)
        df_test_y = df_test.target
    
        n_estimators = int(n_estimators)
        max_depth = int(max_depth)

        clf = lgb.LGBMRegressor(learning_rate = learning_rate, n_estimators = n_estimators, max_depth = max_depth, subsample = subsample, 
                                reg_alpha = reg_alpha, reg_lambda = reg_lambda, colsample_bytree = colsample_bytree, n_jobs = 8, random_state = 123)

        clf.fit(df_train_X, df_train_y)

        lgb_pred_after_optim = clf.predict(df_test_X).round(0)
        temp = MAE(df_test_y, lgb_pred_after_optim)
        
        mae_res.append(temp)
    
    return -np.mean(mae_res)
</code>
</pre>

**2.6.2.3 Bayesian Optimization 적용**

<pre>
<code>
lgb_optimizer = BayesianOptimization(f = lgb_hyper_param, pbounds = lgb_param_bounds, random_state = 123)
lgb_optimizer.maximize(init_points = 5, n_iter = 50)</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649280-f32f6c00-5ef2-11eb-90e5-a130ed149814.png)
![](https://user-images.githubusercontent.com/38639197/105649294-ff1b2e00-5ef2-11eb-989f-3ab616d310e0.png)



**https://user-images.githubusercontent.com/38639197/105649294-ff1b2e00-5ef2-11eb-989f-3ab616d310e0.png**

<pre>
<code>
lgb_bayes_params = lgb_optimizer.max['params']

Bayes_LGB = lgb.LGBMRegressor(learning_rate = lgb_bayes_params['learning_rate'], 
                              n_estimators = int(lgb_bayes_params['n_estimators']), 
                              max_depth = int(lgb_bayes_params['max_depth']), 
                              subsample = lgb_bayes_params['subsample'], 
                              reg_alpha = lgb_bayes_params['reg_alpha'], 
                              reg_lambda = lgb_bayes_params['reg_lambda'], 
                              colsample_bytree = lgb_bayes_params['colsample_bytree'], 
                              n_jobs = 8, random_state = 123)

Bayes_LGB.fit(X_train, y_train)
</code>
</pre>

LGBMRegressor(colsample_bytree=0.6707920158730264,

              learning_rate=0.08855611439598507, max_depth=9, n_estimators=582,

              n_jobs=8, random_state=123, reg_alpha=0.9899240945642725,

              reg_lambda=0.8862945957255598, subsample=0.5573551927974085)


**2.6.4 Test 데이터에 대한 MAE 확인**


<pre>
<code>
lgb_pred_after_optim = Bayes_LGB.predict(X_test).round(0)
lgb_mae_after_optim = MAE(y_test, lgb_pred_after_optim)

print("Bayesian optimization MAE : %.4f" % lgb_mae_after_optim)
</code>
</pre>

Bayesian optimization MAE : 30069.9355

**2.6.5 모델 저장 및 결과 값 저장**

<pre>
<code>
joblib.dump(Bayes_LGB, '../model/Bayes_LGB.pkl') # Bayes_LGB = joblib.load('../model/Bayes_LGB.pkl')
</code>
</pre>

['../model/Bayes_LGB.pkl']

<pre>
<code>
refer_test['lgb_pred'] = lgb_pred_after_optim
</code>
</pre>

<pre>
<code>
refer_test.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649404-75b82b80-5ef3-11eb-9491-4eaf80ded8f0.png)

### 2.7 CatBoost

**2.7.1 평가 지표**

<pre>
<code>
def MAE(y_true, y_pred): 
    return np.mean(np.abs((y_true - y_pred)))
</code>
</pre>

**2.7.2 Model Tuning - Bayesian Optimization**

2.7.2.1 CatBoost Parameter setting

<pre>
<code>
cat_param_bounds = {'learning_rate' : (0.001, 0.1),
                    'iterations':  (100, 1000),
                    'depth': (2, 10),
                    'subsample': (0.4, 1),
                    'l2_leaf_reg': (0, 1)
                    }
</code>
</pre>

2.7.2.2 Bayesian Optimization 적용을 위한 함수 구현


<pre>
<code>
def cat_hyper_param(learning_rate, iterations, depth, subsample, l2_leaf_reg, df = df, n_splits = 10):
    
    cv = KFold(n_splits = n_splits, shuffle = True, random_state = 123)
    
    mae_res = []
    
    for i, (idx_train, idx_test) in enumerate(cv.split(df)) :
        df_train = df.iloc[idx_train]
        df_test = df.iloc[idx_test]
        
        df_train_X = df_train.drop('target', axis=1)
        df_train_y = df_train.target

        df_test_X = df_test.drop('target', axis=1)
        df_test_y = df_test.target
    
        iterations = int(iterations)
        depth = int(depth)

        clf = catboost.CatBoostRegressor(learning_rate = learning_rate, iterations = iterations, 
                                         depth = depth, subsample = subsample, l2_leaf_reg = l2_leaf_reg, thread_count = 7)

        clf.fit(df_train_X, df_train_y, eval_set=(df_test_X, df_test_y), use_best_model = True, verbose = False)

        catreg_pred_after_optim = clf.predict(df_test_X).round(0)
        temp = MAE(df_test_y, catreg_pred_after_optim)
        
        mae_res.append(temp)
    
    return -np.mean(mae_res)
</code>
</pre>

2.7.2.3 Bayesian Optimization 적용

<pre>
<code>

cat_optimizer = BayesianOptimization(f = cat_hyper_param, pbounds = cat_param_bounds, random_state = 123)
cat_optimizer.maximize(init_points = 5, n_iter = 50)

</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649483-d34c7800-5ef3-11eb-8191-c5e79992e0f8.png)
![](https://user-images.githubusercontent.com/38639197/105649496-dc3d4980-5ef3-11eb-95aa-c70465ade466.png)

**2.7.3 최종 Paramter 선정 후 모델 적용**


<pre>
<code>
cat_bayes_params = cat_optimizer.max['params']

Bayes_CAT = catboost.CatBoostRegressor(learning_rate = cat_bayes_params['learning_rate'], 
                                          iterations = int(cat_bayes_params['iterations']), 
                                          depth = int(cat_bayes_params['depth']), 
                                          subsample = cat_bayes_params['subsample'], 
                                          l2_leaf_reg = cat_bayes_params['l2_leaf_reg'], 
                                          thread_count = 5)

Bayes_CAT.fit(X_train, y_train, verbose = False)
</code>
</pre>

<catboost.core.CatBoostRegressor at 0x1e959944e08>


**2.7.4 Test 데이터에 대한 MAE 확인**


<pre>
<code>
cat_pred_after_optim = Bayes_CAT.predict(X_test).round(0)
cat_mae_after_optim = MAE(y_test, cat_pred_after_optim)

print("Bayesian optimization MAE : %.4f" % cat_mae_after_optim)
</code>
</pre>

Bayesian optimization MAE : 25123.2334


**2.7.5 모델 저장 및 결과 값 저장**


<pre>
<code>
joblib.dump(Bayes_CAT, '../model/Bayes_CAT.pkl') # Bayes_CAT = joblib.load('../model/Bayes_CAT.pkl')
</code>
</pre>

['../model/Bayes_CAT.pkl']

<pre>
<code>
refer_test['cat_pred'] = cat_pred_after_optim
</code>
</pre>


<pre>
<code>
refer_test.head()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105649603-30482e00-5ef4-11eb-96b2-bdcb07f0e3eb.png)


### 2.8 결과 정리

**2.8.1 평가 지표 확인**


<pre>
<code>
print("Random Forest Bayesian optimization MAE : %.4f" % rf_mae_after_optim)

print("")

print("Gradient Boosting Machine Bayesian optimization MAE : %.4f" % gbm_mae_after_optim)

print("")

print("XGBoost Bayesian optimization MAE : %.4f" % xgb_mae_after_optim)

print("")

print("LightGBM Bayesian optimization MAE : %.4f" % lgb_mae_after_optim)

print("")

print("Catboost Bayesian optimization MAE : %.4f" % cat_mae_after_optim)
</code>
</pre>

Random Forest Bayesian optimization MAE : 35196.8027

Gradient Boosting Machine Bayesian optimization MAE : 30584.2429

XGBoost Bayesian optimization MAE : 28204.4004

LightGBM Bayesian optimization MAE : 30069.9355

Catboost Bayesian optimization MAE : 25123.2334



2.8.1.1 예측 결과 자료 저장 및 불러오기

<pre>
<code>
# refer_test.to_csv("../data/refer_test.csv", index = False)
refer_test = pd.read_csv("../data/refer_test.csv")
refer_test.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649659-6dacbb80-5ef4-11eb-84f2-73e432d5074f.png)


**2.8.2 Test 자료 그림 결과 확인**

* 행정 구역 현황 순서에 따라 결과물 작성

<pre>
<code>
import cufflinks as cf
from plotly.offline import download_plotlyjs, init_notebook_mode, plot, iplot
import plotly.graph_objects as go

cf.go_offline(connected = True)
</code>
</pre>

<pre>
<code>
def gather( df, key, value, cols ) :
    id_vars = [ col for col in df.columns if col not in cols ]
    id_values = cols
    var_name = key
    value_name = value
    return pd.melt( df, id_vars, id_values, var_name, value_name )
</code>
</pre>

<pre>
<code>
refer_test.columns = ['date', 'province', 'target', 'RF', 'GBM', 'XGBoost', 'LightGBM', 'CatBoost']
</code>
</pre>

<pre>
<code>
province = ['SE', 'BS', 'DG', 'IC', 'GJ', 'DJ', 'US', 'SJ', 'KK', 'KW', 'CB', 'CN', 'JB', 'JN', 'GB', 'GN', 'JJ']
data = []

for idx, value in enumerate(province) :
    data1 = [
        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['target']), name="target"),

        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['RF']), name="RF"),

        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['GBM']), name="GBM"),

        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['XGBoost']), name="XGBoost"),

        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['LightGBM']), name="LightGBM"),

        go.Scatter(x = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['date']), 
                   y = list(refer_test[refer_test['province'] == value].drop('province', axis = 1)['CatBoost']), name="CatBoost")]
    data = data + data1
</code>
</pre>

<pre>
<code>
updatemenus = list([
    dict(buttons=list([
             dict(label = 'Seoul',
                  method = 'update',
                  args = [{'visible': [True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                      ]},
                          {'title': 'Seoul - Traffic in May'}]),
             dict(label = 'Busan',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                      ]},
                          {'title': 'Busan - Traffic in May'}]),
             dict(label = 'Daegu',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Daegu - Traffic in May'}]),
             dict(label = 'Incheon',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Incheon - Traffic in May'}]),
             dict(label = 'Gwangju',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Gwangju - Traffic in May'}]),
             dict(label = 'Deajeon',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Deajeon - Traffic in May'}]),
             dict(label = 'Ulsan',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Ulsan - Traffic in May'}]),
             dict(label = 'Sejong',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Sejong - Traffic in May'}]),
             dict(label = 'Gyeongi',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Gyeongi - Traffic in May'}]),
             dict(label = 'Gangwon',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Gangwon - Traffic in May'}]),
             dict(label = 'Chungbuk',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Chungbuk - Traffic in May'}]),
             dict(label = 'Chungnam',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Chungnam - Traffic in May'}]),
             dict(label = 'Jeonbuk',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Jeonbuk - Traffic in May'}]),
             dict(label = 'Jeonnam',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Jeonnam - Traffic in May'}]),
             dict(label = 'Gyeongbuk',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Gyeongbuk - Traffic in May'}]),
             dict(label = 'Gyeongnam',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True,
                                       False, False, False, False, False, False
                                     ]},
                          {'title': 'Gyeongnam - Traffic in May'}]),
             dict(label = 'Jeju',
                  method = 'update',
                  args = [{'visible': [False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       False, False, False, False, False, False,
                                       True, True, True, True, True, True
                                     ]},
                          {'title': 'Jeju - Traffic in May'}])
        ]),
    )
])
</code>
</pre>

<pre>
<code>
layout = dict(title='Click the button - left', showlegend=True, updatemenus=updatemenus)

fig = go.Figure(data=data, layout=layout)

## offline notebook 용으로 iplot
iplot(fig, filename='base-bar')
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649707-a351a480-5ef4-11eb-8dba-13448975cd98.png)

## 3. 모델 해석

* 교통량이 많은 지역에 대해 모델 해석 적용
* 서울 / 경기도
* 평가지표(MAE) 기준 가장 좋은 모델에 대해서 확인


<pre>
<code>
model_data_test = model_data[model_data['date'] >= pd.to_datetime('2020-05-01')]
</code>
</pre>

<pre>
<code>
shap_data = model_data_test.copy()

shap_data = shap_data.sort_values('date')

del shap_data['date']
del shap_data['target']
</code>
</pre>

### 3.1 서울/경기도 교통량에 대한 모델에서의 해석

**3.1.2 서울**

<pre>
<code>
shap_data_SE = shap_data[shap_data['province_SE'] == 1]
</code>
</pre>

<pre>
<code>
explainer_CAT = shap.TreeExplainer(Bayes_CAT)
shap_values_CAT = explainer_CAT.shap_values(shap_data_SE)
</code>
</pre>

<pre>
<code>
shap.initjs()
shap.force_plot(explainer_CAT.expected_value, shap_values_CAT, shap_data_SE)
</code>
</pre>


**3.1.2 경기도**

<pre>
<code>
shap_data_GG = shap_data[shap_data['province_KK'] == 1]
</code>
</pre>


<pre>
<code>
explainer_CAT = shap.TreeExplainer(Bayes_CAT)
shap_values_CAT = explainer_CAT.shap_values(shap_data_GG)
</code>
</pre>

<pre>
<code>
shap.initjs()
shap.force_plot(explainer_CAT.expected_value, shap_values_CAT, shap_data_GG)
</code>
</pre>


### 3.2 코로나 예측 모델

**3.2.1 과거 1일 지역 교통량**

<pre>
<code>
t_1_dm_usestf_smy = dm_usestf_smy.copy()

t_1_dm_usestf_smy['date'] = t_1_dm_usestf_smy['date'] + pd.to_timedelta(1, 'day')
t_1_dm_usestf_smy.rename(columns = {'target' : 't_1_kor_use_cnt'}, inplace = True)

t_1_dm_usestf_smy.head()</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649822-f9bee300-5ef4-11eb-9ddf-a17352ab1a18.png)

**3.2.2 과거 2일 지역 교통량**

<pre>
<code>
t_2_dm_usestf_smy = dm_usestf_smy.copy()

t_2_dm_usestf_smy['date'] = t_2_dm_usestf_smy['date'] + pd.to_timedelta(2, 'day')
t_2_dm_usestf_smy.rename(columns = {'target' : 't_2_kor_use_cnt'}, inplace = True)

t_2_dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649866-2246dd00-5ef5-11eb-9431-0852f8199715.png)

**3.2.3 과거 3일 지역 교통량**

<pre>
<code>
t_3_dm_usestf_smy = dm_usestf_smy.copy()

t_3_dm_usestf_smy['date'] = t_3_dm_usestf_smy['date'] + pd.to_timedelta(3, 'day')
t_3_dm_usestf_smy.rename(columns = {'target' : 't_3_kor_use_cnt'}, inplace = True)

t_3_dm_usestf_smy.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105649927-5fab6a80-5ef5-11eb-8f16-d31d961403cc.png)

**3.2.4 자료 합치기**

<pre>
<code>
kor_use_cnt_data = dm_usestf_smy.drop('target', axis = 1).merge(t_1_dm_usestf_smy, how = 'left', on = ['date', 'province'])
kor_use_cnt_data = kor_use_cnt_data.merge(t_2_dm_usestf_smy, how = 'left', on = ['date', 'province'])
kor_use_cnt_data = kor_use_cnt_data.merge(t_3_dm_usestf_smy, how = 'left', on = ['date', 'province'])
</code>
</pre>

**3.2.5 코로나 모델 자료 구축**

<pre>
<code>
corona_model_data = kor_use_cnt_data.merge(public_transport_data, how = 'left', on = ['date', 'province'])

corona_model_data  = corona_model_data.merge(trn_data, how = 'left', on = ['date', 'province'])

corona_model_data  = corona_model_data.merge(dm_sttn_suprt_t, how = 'left', on = ['date', 'province'])

corona_model_data  = corona_model_data.merge(corona, how = 'left', on = ['date', 'province'])

corona_model_data = corona_model_data[corona_model_data['date'] >= pd.to_datetime('2020-01-04')]

corona_model_data = corona_model_data.fillna(0)

corona_model_data.isnull().sum()
</code>
</pre>


date                       0

province                   0

t_1_kor_use_cnt            0

t_2_kor_use_cnt            0

t_3_kor_use_cnt            0

t_1_region_bus_use_cnt     0

t_2_region_bus_use_cnt     0

t_3_region_bus_use_cnt     0

t_1_kor_bus_use_cnt        0

t_2_kor_bus_use_cnt        0

t_3_kor_bus_use_cnt        0

t_1_region_sbwy_use_cnt    0

t_2_region_sbwy_use_cnt    0

t_3_region_sbwy_use_cnt    0

t_1_kor_sbwy_use_cnt       0

t_2_kor_sbwy_use_cnt       0

t_3_kor_sbwy_use_cnt       0

t_1_region_trn_use_cnt     0

t_2_region_trn_use_cnt     0

t_3_region_trn_use_cnt     0

t_1_kor_trn_use_cnt        0

t_2_kor_trn_use_cnt        0

t_3_kor_trn_use_cnt        0

t_1_region_sttn_cnt        0

t_1_region_blup_area       0

t_1_region_suprt           0

confirmed_people           0

dtype: int64


**3.2.6 주말 공휴일 변수**

<pre>
<code>
# 주말 변수
def weekday_find(x) :
    x = x.weekday()
    return x

corona_model_data['weekday'] = corona_model_data['date'].apply(weekday_find)
corona_model_data['weekday'] = np.where(corona_model_data['weekday'].isin([5, 6]), 1, 0)

# 공휴일 변수
holiday_index1 = (corona_model_data['date'] >= pd.to_datetime('2020-01-24')) <= pd.to_datetime('2020-01-27'))
holiday_index2 = corona_model_data['date'] == pd.to_datetime('2020-03-01')
holiday_index3 = corona_model_data['date'] == pd.to_datetime('2020-04-15')
holiday_index4 = corona_model_data['date'] == pd.to_datetime('2020-04-30')
holiday_index5 = corona_model_data['date'] == pd.to_datetime('2020-05-05')

holiday_index = holiday_index1 | holiday_index2 | holiday_index3 | holiday_index4 | holiday_index5
corona_model_data['holiday'] = np.where(holiday_index, 1, 0)

corona_model_data.head()
</code>
</pre>

| date | province | t_1_kor_use_cnt | t_2_kor_use_cnt | t_3_kor_use_cnt | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | t_3_region_bus_use_cnt | t_1_kor_bus_use_cnt | t_2_kor_bus_use_cnt | ... | t_3_region_trn_use_cnt | t_1_kor_trn_use_cnt | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | confirmed_people | weekday | holiday |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 51 | 2020-01-04 | 강원도 | 88267.0 | 84760.0 | 46152.0 | 84490.0 | 81675.0 | 43348.0 | 7112297.0 | 6744303.0 | ... | 45265.0 | 850714.0 | 702242.0 | 727850.0 | 5281.0 | 196.0 | 605.54 | 0.0 | 1 | 0 |
| 52 | 2020-01-04 | 경기도 | 2916104.0 | 2757921.0 | 1361597.0 | 2133638.0 | 2019997.0 | 984292.0 | 7112297.0 | 6744303.0 | ... | 83078.0 | 850714.0 | 702242.0 | 727850.0 | 33829.0 | 1212.0 | 1940.58 | 0.0 | 1 | 0 |
| 53 | 2020-01-04 | 경상남도 | 316466.0 | 299480.0 | 168955.0 | 270887.0 | 256394.0 | 136149.0 | 7112297.0 | 6744303.0 | ... | 22170.0 | 850714.0 | 702242.0 | 727850.0 | 7924.0 | 818.0 | 271.73 | 0.0 | 1 | 0 |
| 54 | 2020-01-04 | 경상북도 | 151860.0 | 145782.0 | 80534.0 | 142967.0 | 137620.0 | 76116.0 | 7112297.0 | 6744303.0 | ... | 57315.0 | 850714.0 | 702242.0 | 727850.0 | 11698.0 | 460.0 | 836.10 | 0.0 | 1 | 0 |
| 55 | 2020-01-04 | 광주 | 197311.0 | 188734.0 | 99719.0 | 174208.0 | 167922.0 | 87855.0 | 7112297.0 | 6744303.0 | ... | 14157.0 | 850714.0 | 702242.0 | 727850.0 | 2122.0 | 106.0 | 101.44 | 0.0 | 1 | 0 |


**3.2.7 지역 변수 영문으로 변환**

<pre>
<code>
corona_model_data['province'] = np.where(corona_model_data['province'] == '서울', 'SE', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '부산', 'BS', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '대구', 'DG', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '인천', 'IC', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '광주', 'GJ', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '대전', 'DJ', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '울산', 'US', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '세종', 'SJ', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '경기도', 'KK', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '강원도', 'KW', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '충청북도', 'CB', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '충청남도', 'CN', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '전라북도', 'JB', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '전라남도', 'JN', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '경상북도', 'GB', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '경상남도', 'GN', corona_model_data['province'])
corona_model_data['province'] = np.where(corona_model_data['province'] == '제주도', 'JJ', corona_model_data['province'])
</code>
</pre>

**3.2.8 훈련 및 검증 자료 / 모델 자료 전체 전처리**

* Train : 2020-01-04 ~ 2020-04-30
* Test : 2020-05-01 ~ 2020-05-31

<pre>
<code>
corona_model_data = corona_model_data.sort_values('date').reset_index(drop = True)
corona_model_data.reset_index(drop = True, inplace = True)

train_index = (corona_model_data['date'] < pd.to_datetime('2020-05-01'))
test_index = (corona_model_data['date'] >= pd.to_datetime('2020-05-01'))
</code>
</pre>

<pre>
<code>
corona_model_data = corona_model_data[corona_model_data['province'].isin(['SE', 'KK'])]
</code>
</pre>

<pre>
<code>
corona_model_data = pd.get_dummies(corona_model_data)
</code>
</pre>

<pre>
<code>
train_data = corona_model_data[train_index]
test_data = corona_model_data[test_index]
</code>
</pre>

<pre>
<code>
train_data.head()
</code>
</pre>


| date | t_1_kor_use_cnt | t_2_kor_use_cnt | t_3_kor_use_cnt | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | t_3_region_bus_use_cnt | t_1_kor_bus_use_cnt | t_2_kor_bus_use_cnt | t_3_kor_bus_use_cnt | ... | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | confirmed_people | weekday | holiday | province_KK | province_SE |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 15 | 2020-01-04 | 2916104.0 | 2757921.0 | 1361597.0 | 2133638.0 | 2019997.0 | 984292.0 | 7112297.0 | 6744303.0 | 3536364.0 | ... | 702242.0 | 727850.0 | 33829.0 | 1212.0 | 1940.58 | 0.0 | 1 | 0 | 1 | 0 |
| 16 | 2020-01-04 | 4287823.0 | 4054697.0 | 2209476.0 | 2078547.0 | 1970850.0 | 1045026.0 | 7112297.0 | 6744303.0 | 3536364.0 | ... | 702242.0 | 727850.0 | 21330.0 | 362.0 | 1485.51 | 0.0 | 1 | 0 | 0 | 1 |
| 31 | 2020-01-05 | 2216524.0 | 2916104.0 | 2757921.0 | 1595125.0 | 2133638.0 | 2019997.0 | 5444096.0 | 7112297.0 | 6744303.0 | ... | 850714.0 | 702242.0 | 32666.0 | 1212.0 | 1838.09 | 0.0 | 1 | 0 | 1 | 0 |
| 33 | 2020-01-05 | 3303449.0 | 4287823.0 | 4054697.0 | 1589084.0 | 2078547.0 | 1970850.0 | 5444096.0 | 7112297.0 | 6744303.0 | ... | 850714.0 | 702242.0 | 21062.0 | 362.0 | 1466.56 | 0.0 | 1 | 0 | 0 | 1 |
| 48 | 2020-01-06 | 1705380.0 | 2216524.0 | 2916104.0 | 1222442.0 | 1595125.0 | 2133638.0 | 4263735.0 | 5444096.0 | 7112297.0 | ... | 865682.0 | 850714.0 | 31632.0 | 1212.0 | 1757.26 | 0.0 | 0 | 0 | 1 | 0 |


<pre>
<code>
test_data.head()

</code>
</pre>

| date | t_1_kor_use_cnt | t_2_kor_use_cnt | t_3_kor_use_cnt | t_1_region_bus_use_cnt | t_2_region_bus_use_cnt | t_3_region_bus_use_cnt | t_1_kor_bus_use_cnt | t_2_kor_bus_use_cnt | t_3_kor_bus_use_cnt | ... | t_2_kor_trn_use_cnt | t_3_kor_trn_use_cnt | t_1_region_sttn_cnt | t_1_region_blup_area | t_1_region_suprt | confirmed_people | weekday | holiday | province_KK | province_SE |  |
|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-:|-|
| 2013 | 2020-05-01 | 2281059.0 | 3535787.0 | 3378097.0 | 1153947.0 | 1744352.0 | 1673695.0 | 3829301.0 | 5695590.0 | 5390030.0 | ... | 561158.0 | 404062.0 | 14826.0 | 362.0 | 1035.82 | 0.0 | 0 | 0 | 0 | 1 |
| 2020 | 2020-05-01 | 1509660.0 | 2355385.0 | 2220126.0 | 1088377.0 | 1697687.0 | 1601272.0 | 3829301.0 | 5695590.0 | 5390030.0 | ... | 561158.0 | 404062.0 | 31750.0 | 1212.0 | 1786.94 | 0.0 | 0 | 0 | 1 | 0 |
| 2031 | 2020-05-02 | 2455468.0 | 2281059.0 | 3535787.0 | 1255985.0 | 1153947.0 | 1744352.0 | 4255165.0 | 3829301.0 | 5695590.0 | ... | 534107.0 | 561158.0 | 14858.0 | 362.0 | 1038.17 | 0.0 | 1 | 0 | 0 | 1 |
| 2037 | 2020-05-02 | 1642004.0 | 1509660.0 | 2355385.0 | 1200241.0 | 1088377.0 | 1697687.0 | 4255165.0 | 3829301.0 | 5695590.0 | ... | 534107.0 | 561158.0 | 32445.0 | 1212.0 | 1832.33 | 2.0 | 1 | 0 | 1 | 0 |
| 2047 | 2020-05-03 | 2333736.0 | 2455468.0 | 2281059.0 | 1184716.0 | 1255985.0 | 1153947.0 | 3987773.0 | 4255165.0 | 3829301.0 | ... | 573202.0 | 534107.0 | 14832.0 | 362.0 | 1036.20 | 0.0 | 1 | 0 | 0 | 1 |


<pre>
<code>
del train_data['date']
del test_data['date']
</code>
</pre>

<pre>
<code>
X_train = train_data.drop(['confirmed_people'], axis = 1)
y_train = train_data['confirmed_people']

X_test = test_data.drop(['confirmed_people'], axis = 1)
y_test = test_data['confirmed_people']

df = pd.concat([X_train, y_train], axis = 1).reset_index(drop = True)
</code>
</pre>


**3.2.9 CatBoost**

* 성능이 제일 좋은 모형으로 진행



<pre>
<code>
def MAE(y_true, y_pred): 
    return np.mean(np.abs((y_true - y_pred)))
</code>
</pre>

<pre>
<code>
cat_param_bounds = {'learning_rate' : (0.001, 0.1),
                    'iterations':  (100, 1000),
                    'depth': (2, 10),
                    'subsample': (0.4, 1),
                    'l2_leaf_reg': (0, 1)
                    }
</code>
</pre>

<pre>
<code>
def cat_hyper_param(learning_rate, iterations, depth, subsample, l2_leaf_reg, df = df, n_splits = 10):
    
    cv = KFold(n_splits = n_splits, shuffle = True, random_state = 123)
    
    mae_res = []
    
    for i, (idx_train, idx_test) in enumerate(cv.split(df)) :
        df_train = df.iloc[idx_train]
        df_test = df.iloc[idx_test]
        
        df_train_X = df_train.drop('confirmed_people', axis=1)
        df_train_y = df_train.confirmed_people

        df_test_X = df_test.drop('confirmed_people', axis=1)
        df_test_y = df_test.confirmed_people
    
        iterations = int(iterations)
        depth = int(depth)

        clf = catboost.CatBoostRegressor(learning_rate = learning_rate, iterations = iterations, 
                                         depth = depth, subsample = subsample, l2_leaf_reg = l2_leaf_reg, thread_count = 7)

        clf.fit(df_train_X, df_train_y, eval_set=(df_test_X, df_test_y), use_best_model = True, verbose = False)

        catreg_pred_after_optim = clf.predict(df_test_X).round(0)
        temp = MAE(df_test_y, catreg_pred_after_optim)
        
        mae_res.append(temp)
    
    return -np.mean(mae_res)
</code>
</pre>

<pre>
<code>
cat_optimizer = BayesianOptimization(f = cat_hyper_param, pbounds = cat_param_bounds, random_state = 123)
cat_optimizer.maximize(init_points = 5, n_iter = 50)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105650258-9766e200-5ef6-11eb-9a76-fafa16d3ac22.png)
![](https://user-images.githubusercontent.com/38639197/105650273-a352a400-5ef6-11eb-9c29-edb0f87d1c4b.png)

<pre>
<code>
cat_bayes_params = cat_optimizer.max['params']

Bayes_CAT_corona = catboost.CatBoostRegressor(learning_rate = cat_bayes_params['learning_rate'], 
                                              iterations = int(cat_bayes_params['iterations']), 
                                              depth = int(cat_bayes_params['depth']), 
                                              subsample = cat_bayes_params['subsample'], 
                                              l2_leaf_reg = cat_bayes_params['l2_leaf_reg'], 
                                              thread_count = 5)

Bayes_CAT_corona.fit(X_train, y_train, verbose = False)
</code>
</pre>

<catboost.core.CatBoostRegressor at 0x2a662ccaec8>


<pre>
<code>
cat_pred_after_optim = Bayes_CAT_corona.predict(X_test).round(0)
cat_mae_after_optim = MAE(y_test, cat_pred_after_optim)

print("Bayesian optimization MAE : %.4f" % cat_mae_after_optim)
</code>
</pre>

Bayesian optimization MAE : 2.4839


<pre>
<code>
joblib.dump(Bayes_CAT_corona, '../model/Bayes_CAT_corona.pkl') # Bayes_CAT_corona = joblib.load('../model/Bayes_CAT_corona.pkl')
</code>
</pre>

['../model/Bayes_CAT_corona.pkl']

**3.2.10 서울 코로나에 대한 모델에서의 해석**

<pre>
<code>
corona_model_data_test = corona_model_data[corona_model_data['date'] >= pd.to_datetime('2020-05-01')]
</code>
</pre>

<pre>
<code>
shap_data = corona_model_data_test.copy()

shap_data = shap_data.sort_values('date')

del shap_data['date']
del shap_data['confirmed_people']
</code>
</pre>

<pre>
<code>
shap_data_SE = shap_data[shap_data['province_SE'] == 1]
</code>
</pre>

<pre>
<code>
explainer_CAT = shap.TreeExplainer(Bayes_CAT_corona)
shap_values_CAT = explainer_CAT.shap_values(shap_data_SE)
</code>
</pre>

<pre>
<code>
shap.initjs()
shap.force_plot(explainer_CAT.expected_value, shap_values_CAT, shap_data_SE)
</code>
</pre>

**3.2.11 경기도 코로나에 대한 모델에서의 해석**

<pre>
<code>
shap_data_GG = shap_data[shap_data['province_KK'] == 1]
</code>
</pre>

<pre>
<code>
explainer_CAT = shap.TreeExplainer(Bayes_CAT_corona)
shap_values_CAT = explainer_CAT.shap_values(shap_data_GG)
</code>
</pre>

<pre>
<code>
shap.initjs()
shap.force_plot(explainer_CAT.expected_value, shap_values_CAT, shap_data_GG)
</code>
</pre>

## 3.3 모델에 대한 결과 해석

자료의 형태는 시간에 따라 자료의 값이 계속 바뀌는 다이내믹 데이터 마트(Dynamic data mart)로 구성되어있다.
과거의 자료로 미래를 예측하는 데이터 마트를 구성해야 트리 기반 모형을 적용하였을 때에도 시계열적인 결과를 볼 수 있다.

먼저, 2.8 결과 정리에서 검증 자료의 실제 결과를 시각화 하였으며, 시간에 따라 교통량의 추세를 잘 따라감을 확인할 수 있다.
2.8.1 평가 지표 확인을 통해 검증 자료를 제일 잘 예측한 모형은 CatBoost이며, 자세한 설명은 링크 부분을 보면 많은 도움이 될 것이다.
교통량을 예측하는 모델링을 통해 현재 만들어 놓은 모형이 잘 설명함을 시각적으로 확인할 수 있다.

시각적으로 표현한 지역에 따른 교통량 예측 결과에 대해 각 설명변수들이 어떻게 반응하는지를 확인을 해보았으며, 코로나와 교통량의 관계를 살펴보았다.
복잡한 Black-Box 모형을 해석하기 위해 Shap 방법론을 이용하였으며, 자세한 설명은 링크 부분을 보면 많은 도움이 될 것이다. Shapley value를 통해 모델 해석을 하였을 때, 코로나가 상승하는 구간 그리고 주말에는 교통량은 감소하였고 코로나 발생과 주말은 교통량에 영향을 유의미하게 줌을 확인하였다.
다음으로 코로나 예측을 위해 교통량 자료를 활용해보았으며, Shapley value를 통해 코로나 발생에 휴일이 유의미한 결과를 주어 처음 제시한 결과에 뒷받침할 수 있는 근거가 됨을 확인하였다.


참고 자료

* [catboost 설명 링크](https://dailyheumsi.tistory.com/136)
* [shapley value 설명 링크](https://datanetworkanalysis.github.io/2019/12/23/shap1)


본 저작물의 저작권은 Apache License v2.0을 따릅니다.