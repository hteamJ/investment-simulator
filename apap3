import streamlit as st
import pandas as pd

st.set_page_config(page_title="포트폴리오 시뮬레이터", layout="wide")

# 1. 사이드바: 종목 설정
st.sidebar.header("투자 종목 구성")
if 'portfolio' not in st.session_state:
    st.session_state.portfolio = [{'종목명': 'TSLA', '적립액': 100000, '주기': '월', '연성장률': 18.0}]

for i, item in enumerate(st.session_state.portfolio):
    with st.sidebar.expander(f"종목 {i+1}: {item['종목명']}", expanded=True):
        item['종목명'] = st.text_input("종목 티커", item['종목명'], placeholder="예: TSLA, NVDA", key=f"name_{i}").upper()
        item['적립액'] = st.number_input("적립 금액(원)", value=item['적립액'], step=10000, key=f"amt_{i}")
        item['주기'] = st.selectbox("적립 주기", ["일", "주", "월"], index=["일", "주", "월"].index(item['주기']), key=f"period_{i}")
        item['연성장률'] = st.slider("연 성장률(%)", 0.0, 50.0, item['연성장률'], key=f"rate_{i}")

if st.sidebar.button("➕ 종목 추가"):
    st.session_state.portfolio.append({'종목명': 'NEW', '적립액': 100000, '주기': '월', '연성장률': 10.0})
    st.rerun()

st.sidebar.divider()
exchange_rate = st.sidebar.number_input("달러 환율 (1$당 원화)", value=1400.0, step=10.0)
years = st.sidebar.slider("투자 기간 (년)", 1, 30, 10)

# 2. 오른쪽 화면: 분석 및 시각화
st.title("📊 포트폴리오 분석 대시보드")

# 주기별 가중치 계산
def get_annual_factor(period):
    if period == "일": return 365
    if period == "주": return 52
    return 12

# 데이터 계산 (숫자 기반 인덱스 사용으로 정렬 문제 해결)
results = {}
for item in st.session_state.portfolio:
    annual_contrib = item['적립액'] * get_annual_factor(item['주기'])
    monthly_contrib = annual_contrib / 12
    
    balance = 0
    monthly_rate = (item['연성장률'] / 100) / 12
    history = []
    
    for m in range(1, (years * 12) + 1):
        balance = (balance + monthly_contrib) * (1 + monthly_rate)
        if m % 12 == 0: history.append(balance)
    results[item['종목명']] = history

# 숫자 인덱스를 사용하여 정렬 보장
df_res = pd.DataFrame(results, index=range(1, years + 1))
df_res.index.name = '년차'

# 요약 결과
total_krw = df_res.iloc[-1].sum()
col1, col2 = st.columns(2)
col1.metric("최종 예상 자산 (원)", f"{total_krw:,.0f} 원")
col2.metric("최종 예상 자산 (달러)", f"{total_krw / exchange_rate:,.2f} $")

# 그래프 (정렬된 df_res 사용)
st.subheader("종목별 자산 성장 추이")
st.line_chart(df_res)

# 상세 데이터 표 (출력할 때만 '년'을 붙임)
st.subheader("연도별 상세 적립 자산 (원)")
display_df = df_res.copy()
display_df.index = [f"{i}년" for i in display_df.index]
st.dataframe(display_df.style.format("{:,.0f}"))
