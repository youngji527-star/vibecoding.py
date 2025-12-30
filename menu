import streamlit as st
import pandas as pd
import os

# 페이지 설정
st.set_page_config(page_title="AI 맞춤형 여행자 키오스크", layout="wide")

# 데이터 불러오기 함수
@st.cache_data
def load_data():
    # 데이터 파일이 같은 폴더에 있다고 가정
    file_path = 'menu_data.csv'
    if os.path.exists(file_path):
        df = pd.read_csv(file_path)
        return df
    else:
        # 파일이 없을 경우를 대비한 샘플 데이터
        data = {
            'gender': ['남성', '여성', '남성', '여성', '전체'],
            'age_range': ['20대', '30대', '20대', '40대', '전체'],
            'region': ['동남아', '유럽', '중앙아시아', '동남아', '전체'],
            'menu_name': ['비빔밥', '불고기', '떡볶이', '김치찌개', '잡채'],
            'rank': [1, 1, 2, 1, 3],
            'description': ['신선한 나물과 고추장의 조화', '달콤 짭짤한 한국식 고기 요리', '매콤달콤한 한국의 대표 간식', '깊은 맛의 김치와 돼지고기', '탱글한 당면과 채소의 만남'],
            'image_path': ['https://via.placeholder.com/150', 'https://via.placeholder.com/150', 'https://via.placeholder.com/150', 'https://via.placeholder.com/150', 'https://via.placeholder.com/150']
        }
        return pd.DataFrame(data)

df = load_data()

# 사이드바: 사용자 입력
st.sidebar.title("👤 맞춤 설정")
st.sidebar.info("당신의 정보를 입력하면 딱 맞는 메뉴를 추천해 드립니다!")

gender = st.sidebar.selectbox("성별을 선택하세요", ["전체", "남성", "여성"])
age = st.sidebar.selectbox("연령대를 선택하세요", ["전체", "20대", "30대", "40대", "50대", "60대 이상"])
region = st.sidebar.selectbox("국적/지역을 선택하세요", ["전체", "동남아", "유럽", "중앙아시아", "북미", "기타"])

# 메인 화면
st.title("🍴 Traveler's Personalized Menu")
st.subheader(f"📍 {gender} | {age} | {region} 여행자를 위한 추천 메뉴")

# 필터링 로직
filtered_df = df.copy()

if gender != "전체":
    filtered_df = filtered_df[filtered_df['gender'] == gender]
if age != "전체":
    filtered_df = filtered_df[filtered_df['age_range'] == age]
if region != "전체":
    filtered_df = filtered_df[filtered_df['region'] == region]

# 만약 필터링 결과가 적으면 '전체' 데이터를 섞어서 보여줌 (추천 알고리즘 보완)
if len(filtered_df) < 3:
    st.warning("선택하신 조건의 데이터가 부족하여 인기 메뉴 위주로 추천해 드립니다.")
    filtered_df = df.sort_values(by='rank').head(10)
else:
    filtered_df = filtered_df.sort_values(by='rank').head(10)

# 결과 표시
if not filtered_df.empty:
    # 2열로 배치
    cols = st.columns(2)
    
    for i, (index, row) in enumerate(filtered_df.iterrows()):
        col_idx = i % 2
        with cols[col_idx]:
            with st.container():
                st.markdown(f"### {i+1}위. {row['menu_name']}")
                # 이미지가 로컬 파일일 수도 있고 URL일 수도 있음
                st.image(row['image_path'], use_container_width=True)
                st.write(f"**설명:** {row['description']}")
                st.button(f"{row['menu_name']} 담기", key=f"btn_{i}")
                st.divider()
else:
    st.error("추천할 수 있는 메뉴 데이터가 없습니다.")

# 푸터
st.caption("© 2024 Personalized Kiosk System for Travelers")
