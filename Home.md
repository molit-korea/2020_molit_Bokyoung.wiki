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

1.1.10 Tableau 결과 시각화
<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>


<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>


<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>


<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>


<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>
