!mkdir -p ~/aiffel/data_analysis_basic/data
!ln -s ~/data/* ~/aiffel/data_analysis_basic/data

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
plt.style.use('default')

entry_data = pd.read_csv('/aiffel/data/entry_data.csv')
sales_data = pd.read_csv('/aiffel/data/sales_data.csv')
item_data = pd.read_csv('/aiffel/data/item_data.csv')
item_entry_data = pd.read_csv('/aiffel/data/item_entry_data.csv')

entry_data
sales_data
item_data
item_entry_data

# 문제 1: 월별 매출액 추세
# 활용할 데이터(sales_data)를 temp_var로 정의하기
temp_var0 = sales_data.copy()

# temp_var의 date열을 만들고, sales_date의 결제일시 중 앞에서 7번째 값까지 할당
temp_var0['date'] = sales_data['결제일시'].astype(str).str[:7]

temp_var0.head()

# sales_data의 결제금액에 포함된 쉼표(,) 지우기
sales_data['결제금액'] = sales_data['결제금액'].astype(str).str.replace(',', '', regex=False)

# sales_data의 결제금액을 숫자형태로 바꾸기
temp_var0['payment'] = pd.to_numeric(sales_data['결제금액'], errors='coerce')

# temp_var의 payment열을 date 기준으로 집계하기
payment_data = (
    temp_var0.groupby('date', as_index=True)['payment']
            .sum()
            .sort_index()
)

payment_data

# 집계 결과를 시각화하기
df = payment_data.reset_index()
df.columns = ['date', 'payment']

ax = sns.barplot(data=df, x='date', y='payment', ci=None, estimator=sum)
ax.set_title('Monthly Payment')
plt.xticks(rotation=45); plt.tight_layout(); plt.show()

# 문제 2: 가장 인기 있는 음식/음료
# temp_var의 상품명을 value_counts를 이용해 집계하기
# 주의! value_counts로 바로 집계하면 판매취소와 결제취소가 함께 집계됩니다.
# 따라서 '판매수량' 칼럼 값이 '-1'인 데이터를 제외하고 집계해야 합니다.
# 힌트 코드 : temp_var[temp_var['판매수량']==-1]
vc = (
    temp_var0.loc[temp_var0['판매수량'] == 1, '상품명']
    .value_counts()
)

# 집계 결과를 데이터프레임으로 변환하고, 상위 10개 선정하기
df_items = vc.rename_axis('상품명').reset_index(name='판매건수')

items_count = df_items.head(10)
temp_var0

items_count

# 한글이 포함된 시각화를 위해 Matplotlib 설정
import matplotlib as mpl
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

fontpath = '/usr/share/fonts/truetype/nanum/NanumBarunGothic.ttf'
font = fm.FontProperties(fname=fontpath, size=9)
plt.rc('font', family='NanumBarunGothic') 
mpl.font_manager.findfont(font)
print("완료!")

# 집계 결과를 시각화하기
plt.figure(figsize=(8,8))
ax = sns.barplot(data=items_count, x='상품명', y='판매건수', ci=None)
ax.set_title('Top 10 Items by Count')
ax.set_xlabel('상품명'); ax.set_ylabel('판매건수')
plt.xticks(rotation=45)
for c in ax.containers:
    ax.bar_label(c, fmt='%d')
plt.tight_layout()
plt.show()

# temp_var의 payment열을 상품명을 기준으로 집계하기
item_payment = temp_var0.groupby('상품명', as_index=True)['payment'].sum()

# item_payment의 값을 내림차순으로 정렬하고 상위 10개 도출하기
items_payment = item_payment.sort_values(ascending=False).head(10)

items_payment

# 집계 결과 시각화하기
df = items_payment.rename_axis('상품명').to_frame('payment').reset_index()

plt.figure(figsize=(8,8))
ax = sns.barplot(data=df, x='상품명', y='payment', orient='v', ci=None)
ax.set_title('Top 10 품목 매출')
ax.set_xlabel('상품명'); ax.set_ylabel('매출액')
plt.xticks(rotation=45)
for c in ax.containers:
    ax.bar_label(c, fmt='%.0f')
plt.tight_layout(); plt.show()

# 문제 3: 가장 많이 팔린 입장권 종류
# 활용할 데이터(entry_data)를 temp_var로 정의하기
temp_var1 = entry_data.copy()

# temp_var의 금액을 숫자형태로 변환하기
temp_var1['price'] = pd.to_numeric(entry_data['금액'], errors='coerce')

# temp_var의 금액을 요금제명을 기준으로 집계하기
tickets = temp_var1.groupby('요금제명', as_index=True)['price'].sum()

# tickets의 값을 내림차순으로 정렬하고 상위 10개 도출하기
entry_payment = tickets.sort_values(ascending=False).head(10)
entry_payment

# 집계 결과 시각화하기
df = entry_payment.rename_axis('요금제명').to_frame('price').reset_index()

plt.figure(figsize=(8,8))
ax = sns.barplot(data=df, x='요금제명', y='price', orient='v', ci=None)
ax.set_title('Top 10 요금제 매출')
ax.set_xlabel('요금제'); ax.set_ylabel('매출액')
plt.xticks(rotation=45)
for c in ax.containers:
    ax.bar_label(c, fmt='%.0f')
plt.tight_layout(); plt.show()

# 월별로 각 요금제의 매출을 히트맵으로 시각화해보자.
temp_var1['date'] = entry_data['입실'].astype(str).str[:7]
temp_var1.head()

ct = pd.crosstab(index=temp_var1['요금제명'], columns=temp_var1['date'])

mask_zero = (ct == 0)

plt.figure(figsize=(12, 8))
ax = sns.heatmap(
    ct,
    cmap='rocket_r',
    robust= True,
    mask=mask_zero,
    linewidths=0.3, linecolor='white',
    annot=True, fmt='.0f',
    annot_kws=dict(color='blue', size=10)
)
ax.set_title('월별 요금제명 건수 히트맵')
ax.set_xlabel('date'); ax.set_ylabel('요금제명')
plt.xticks(rotation=45, ha='right')
plt.tight_layout(); plt.show()

top10 = (temp_var0.groupby('상품명')['상품명']
           .count()
           .sort_values(ascending=False)
           .head(10)
           .index)
df_top10 = temp_var0[temp_var0['상품명'].isin(top10)].copy()
ct1 = pd.crosstab(index=df_top10['상품명'],
columns=df_top10['date'])

plt.figure(figsize=(10, 6))
ax = sns.heatmap(
    ct1,
    cmap='rocket_r',
    robust= True,
    linewidths=0.3, linecolor='white',
    annot=True, fmt='.0f',
    annot_kws=dict(color='blue', size=12)
)
ax.set_title("월별 Top10 상품명 건수 히트맵")
ax.set_xlabel("date"); ax.set_ylabel("상품명")
plt.xticks(rotation=45, ha='right')
plt.tight_layout(); plt.show()

least6_dates = (
    temp_var1.groupby('date')['요금제명'].count()
    .nsmallest(6)
    .index
)
df_sel = temp_var1[temp_var1['date'].isin(least6_dates)].copy()

ct2 = pd.crosstab(index=df_sel['요금제명'], columns=df_sel['date'])

mask_zero = (ct2 == 0)
data = ct2.replace(0, np.nan)

plt.figure(figsize=(10, 7))
ax = sns.heatmap(
    data,
    mask=mask_zero,
    cmap='rocket_r',
    vmin=0, robust=True,
    annot=True, fmt='.0f',
    annot_kws=dict(color='blue', size=9),
    linewidths=0.3, linecolor='white'
)
ax.set_title("건수가 가장 적은 6개 date의 요금제별 건수 히트맵")
ax.set_xlabel("date"); ax.set_ylabel("요금제명")
plt.xticks(rotation=45, ha='right')
plt.tight_layout(); plt.show()

exclude = ['한국대생 입장권(종일권)', '한국대생 무제한 입장권']

df_f = temp_var1[~temp_var1['요금제명'].isin(exclude)].copy()

month_cnt = (df_f.groupby('date')['요금제명'].count().reset_index(name='count'))

plt.figure(figsize=(10,5))
ax = sns.barplot(data=month_cnt, x='date', y='count', ci=None)
ax.set_title("월별 결제 건수(한국대생 종일/무제한 제외)")
ax.set_xlabel("월"); ax.set_ylabel("건수")
plt.xticks(rotation=45, ha='right')
for c in ax.containers:
    ax.bar_label(c, fmt='%d')
plt.tight_layout(); plt.show()

데이터 분석 결과, 카페의 매출액은 이용권 판매나 상품 판매 측면에서 보았을때, 한국대생들에 의한 영향을 많이 받는다. 
현재 월별 요금제 결제 건수를 데잋터 분석을 통해 살펴본 결과, 메이져 고객층인 한국대생들이 학기 중일때와 방학일때 결제 건 수가 현저히 차이난다. 따라서, 방학 시즌에는 특별 프로모션을 진행하는 방법을 통해서 방학 시즌에도 한국대생들의 구매율을 높일 수 있을 것이다. 또한, 한국대생 대상 요금제 두개를 제외하고 나머지 요금제들의 결제 건 수를 보면, 상반기보다 하반기에 전체적으로 줄어들고 있는데, 각종 프로모션을 진행하여 일반 이용자들의 구매율을 촉진시킬 수 있을 것이다.
또한, 월별 상품 판매량을 보아도, 방학 시즌에 현저히 판매량이 감소한다. 이는 카페 이용 고객에 따라 상품 판매량이 결정된다는 것을 보여주고, 결국 고객 유치 문제를 해결 할 수 있다면 상품 판매량도 높일 수 있을 것이다.
상품 판매 매출액을 높이기 위해서는 가격 탄력성도 조사해볼 필요가 있다. 가격을 소폭 상승/하락 시켰을때 핀매량 변화를 데이터 분석을 통해 살펴보고 가격을 결정한다면 매출을 더 높일 수 있을 것이다. 
