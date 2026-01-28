
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>손한현 포트폴리오</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background: #1a1d29;
            min-height: 100vh;
            overflow: hidden;
        }
        
        .factory-container {
            position: relative;
            width: 100%;
            height: 100vh;
            background: linear-gradient(180deg, #0f1117 0%, #1a1d29 50%, #2a2e3f 100%);
        }
        
        /* 컨베이어 벨트 */
        .conveyor-belt {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 150px;
            background: linear-gradient(180deg, #2c3e50 0%, #34495e 100%);
            border-top: 4px solid #1a252f;
            overflow: hidden;
        }
        
        .conveyor-belt::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 200%;
            height: 100%;
            background: repeating-linear-gradient(
                90deg,
                transparent 0px,
                transparent 40px,
                rgba(0, 0, 0, 0.2) 40px,
                rgba(0, 0, 0, 0.2) 43px
            );
            animation: beltMove 3s linear infinite;
        }
        
        @keyframes beltMove {
            0% { transform: translateX(0); }
            100% { transform: translateX(-43px); }
        }
        
        .belt-rollers {
            position: absolute;
            bottom: -15px;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 50px;
        }
        
        .roller {
            width: 30px;
            height: 30px;
            background: #1a252f;
            border-radius: 50%;
            border: 3px solid #34495e;
            animation: rotate 2s linear infinite;
        }
        
        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* 박스 컨테이너 */
        .boxes-container {
            position: absolute;
            bottom: 150px;
            left: 0;
            width: 100%;
            height: calc(100vh - 150px);
            display: flex;
            align-items: center;
            overflow: hidden;
        }
        
        .boxes-track {
            display: flex;
            gap: 300px;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
            padding: 0 calc(50vw - 250px);
        }
        
        .box {
            min-width: 500px;
            position: relative;
            animation: boxFloat 3s ease-in-out infinite;
        }
        
        @keyframes boxFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
        }
        
        .box:nth-child(2) { animation-delay: 0.5s; }
        .box:nth-child(3) { animation-delay: 1s; }
        .box:nth-child(4) { animation-delay: 1.5s; }
        .box:nth-child(5) { animation-delay: 2s; }
        
        /* 3D 박스 스타일 */
        .box-3d {
            width: 500px;
            height: 400px;
            position: relative;
            transform-style: preserve-3d;
        }
        
        .box-front {
            width: 100%;
            height: 100%;
            background: linear-gradient(145deg, #3a4254 0%, #2a2e3f 100%);
            border: 2px solid rgba(52, 152, 219, 0.3);
            border-radius: 12px;
            padding: 50px 40px;
            box-shadow: 
                0 20px 60px rgba(0, 0, 0, 0.5),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
            position: relative;
        }
        
        .box-front::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(90deg, #3498db, #2ecc71, #e74c3c, #f39c12);
            border-radius: 12px 12px 0 0;
        }
        
        .box-front::after {
            content: '';
            position: absolute;
            bottom: -30px;
            left: 20px;
            right: 20px;
            height: 30px;
            background: linear-gradient(180deg, rgba(0,0,0,0.4) 0%, transparent 100%);
            border-radius: 0 0 50% 50%;
            filter: blur(10px);
        }
        
        .box-label {
            position: absolute;
            top: 20px;
            right: 30px;
            font-size: 14px;
            color: #5a6c7d;
            font-weight: 600;
            background: rgba(0, 0, 0, 0.3);
            padding: 8px 15px;
            border-radius: 20px;
        }
        
        .box-title {
            font-size: 18px;
            font-weight: 500;
            color: #7f8c9d;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .box-title::before {
            content: '';
            width: 5px;
            height: 22px;
            background: #3498db;
            display: inline-block;
            border-radius: 2px;
            box-shadow: 0 0 10px rgba(52, 152, 219, 0.5);
        }
        
        .box-content {
            font-size: 26px;
            line-height: 1.7;
            color: #e8eef5;
            font-weight: 400;
        }
        
        .name-box .box-content {
            font-size: 60px;
            font-weight: 700;
            color: #ffffff;
            letter-spacing: 4px;
            margin-bottom: 20px;
            text-shadow: 0 4px 20px rgba(52, 152, 219, 0.3);
        }
        
        .name-box .subtitle {
            font-size: 24px;
            color: #7f8c9d;
            font-weight: 300;
            letter-spacing: 2px;
        }
        
        .plan-list {
            list-style: none;
            padding: 0;
        }
        
        .plan-list li {
            padding: 16px 0 16px 35px;
            position: relative;
            font-size: 24px;
            color: #e8eef5;
            line-height: 1.7;
            margin-bottom: 12px;
        }
        
        .plan-list li::before {
            content: '';
            position: absolute;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 12px;
            height: 12px;
            background: #3498db;
            border-radius: 50%;
            box-shadow: 0 0 15px rgba(52, 152, 219, 0.6);
        }
        
        .contact-link {
            color: #3498db;
            text-decoration: none;
            font-weight: 500;
            font-size: 26px;
            transition: all 0.3s ease;
            display: inline-block;
            padding: 18px 35px;
            background: rgba(52, 152, 219, 0.1);
            border-radius: 10px;
            border: 2px solid rgba(52, 152, 219, 0.3);
        }
        
        .contact-link:hover {
            background: rgba(52, 152, 219, 0.2);
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(52, 152, 219, 0.4);
        }
        
        /* 네비게이션 */
        .nav-buttons {
            position: fixed;
            bottom: 200px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 25px;
            z-index: 100;
        }
        
        .nav-btn {
            width: 60px;
            height: 60px;
            background: rgba(52, 152, 219, 0.2);
            border: 3px solid rgba(52, 152, 219, 0.5);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            color: #3498db;
            font-size: 24px;
            font-weight: 700;
            backdrop-filter: blur(10px);
        }
        
        .nav-btn:hover {
            background: rgba(52, 152, 219, 0.4);
            border-color: #3498db;
            transform: scale(1.15);
            box-shadow: 0 0 25px rgba(52, 152, 219, 0.5);
        }
        
        .dots {
            position: fixed;
            bottom: 280px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 15px;
            z-index: 100;
        }
        
        .dot {
            width: 14px;
            height: 14px;
            background: rgba(52, 152, 219, 0.3);
            border-radius: 50%;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }
        
        .dot.active {
            background: #3498db;
            width: 35px;
            border-radius: 7px;
            box-shadow: 0 0 15px rgba(52, 152, 219, 0.6);
        }
        
        @media (max-width: 768px) {
            .boxes-track {
                padding: 0 calc(50vw - 160px);
            }
            
            .box {
                min-width: 320px;
            }
            
            .box-3d {
                width: 320px;
                height: 420px;
            }
            
            .box-front {
                padding: 35px 25px;
            }
            
            .name-box .box-content {
                font-size: 40px;
            }
            
            .name-box .subtitle {
                font-size: 18px;
            }
            
            .box-content {
                font-size: 18px;
            }
            
            .plan-list li {
                font-size: 18px;
            }
            
            .contact-link {
                font-size: 18px;
                padding: 14px 25px;
            }
            
            .nav-buttons {
                bottom: 180px;
            }
            
            .dots {
                bottom: 250px;
            }
        }
    </style>
</head>
<body>
    <div class="factory-container">
        <!-- 박스들이 움직이는 영역 -->
        <div class="boxes-container">
            <div class="boxes-track" id="boxesTrack">
                <!-- Box 1: 이름 -->
                <div class="box">
                    <div class="box-3d">
                        <div class="box-front name-box">
                            <div class="box-label">BOX 1/5</div>
                            <div class="box-title">Portfolio</div>
                            <div class="box-content">손한현</div>
                            <div class="subtitle">Son Han Hyun</div>
                        </div>
                    </div>
                </div>
                
                <!-- Box 2: 전공 -->
                <div class="box">
                    <div class="box-3d">
                        <div class="box-front">
                            <div class="box-label">BOX 2/5</div>
                            <div class="box-title">전공 및 학년</div>
                            <div class="box-content">산업시스템공학부<br>3학년</div>
                        </div>
                    </div>
                </div>
                
                <!-- Box 3: 올해 계획 -->
                <div class="box">
                    <div class="box-3d">
                        <div class="box-front">
                            <div class="box-label">BOX 3/5</div>
                            <div class="box-title">올해 계획</div>
                            <ul class="plan-list">
                                <li>빅데이터 관련 대회에서 수상하기</li>
                                <li>토익 점수 올리기</li>
                                <li>일본 여행 가기</li>
                            </ul>
                        </div>
                    </div>
                </div>
                
                <!-- Box 4: 자기소개 -->
                <div class="box">
                    <div class="box-3d">
                        <div class="box-front">
                            <div class="box-label">BOX 4/5</div>
                            <div class="box-title">자기소개</div>
                            <div class="box-content">하고 싶은 게 많아 진로를 뚜렷하게 정하지 못했지만 가장 최종적인 목적은 내가 만족해하며 행복하게 사는 것입니다.</div>
                        </div>
                    </div>
                </div>
                
                <!-- Box 5: 연락처 -->
                <div class="box">
                    <div class="box-3d">
                        <div class="box-front">
                            <div class="box-label">BOX 5/5</div>
                            <div class="box-title">연락처</div>
                            <a href="mailto:todnsths@naver.com" class="contact-link">todnsths@naver.com</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- 컨베이어 벨트 -->
        <div class="conveyor-belt">
            <div class="belt-rollers">
                <div class="roller"></div>
                <div class="roller"></div>
                <div class="roller"></div>
                <div class="roller"></div>
                <div class="roller"></div>
            </div>
        </div>
        
        <!-- 네비게이션 -->
        <div class="nav-buttons">
            <div class="nav-btn" id="prevBtn">←</div>
            <div class="nav-btn" id="nextBtn">→</div>
        </div>
        
        <div class="dots" id="dots"></div>
    </div>
    
    <script>
        const boxesTrack = document.getElementById('boxesTrack');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        const dotsContainer = document.getElementById('dots');
        
        let currentBox = 0;
        const totalBoxes = 5;
        const boxWidth = window.innerWidth <= 768 ? 620 : 800; // box width + gap
        
        // Create dots
        for (let i = 0; i < totalBoxes; i++) {
            const dot = document.createElement('div');
            dot.className = 'dot';
            if (i === 0) dot.classList.add('active');
            dot.addEventListener('click', () => goToBox(i));
            dotsContainer.appendChild(dot);
        }
        
        function updateBoxes() {
            const offset = currentBox * boxWidth;
            boxesTrack.style.transform = `translateX(-${offset}px)`;
            
            document.querySelectorAll('.dot').forEach((dot, index) => {
                dot.classList.toggle('active', index === currentBox);
            });
        }
        
        function goToBox(index) {
            currentBox = index;
            updateBoxes();
        }
        
        prevBtn.addEventListener('click', () => {
            currentBox = (currentBox - 1 + totalBoxes) % totalBoxes;
            updateBoxes();
        });
        
        nextBtn.addEventListener('click', () => {
            currentBox = (currentBox + 1) % totalBoxes;
            updateBoxes();
        });
        
        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') {
                currentBox = (currentBox - 1 + totalBoxes) % totalBoxes;
                updateBoxes();
            } else if (e.key === 'ArrowRight') {
                currentBox = (currentBox + 1) % totalBoxes;
                updateBoxes();
            }
        });
        
        // Touch support
        let touchStartX = 0;
        let touchEndX = 0;
        
        boxesTrack.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        });
        
        boxesTrack.addEventListener('touchend', (e) => {
            touchEndX = e.changedTouches[0].screenX;
            if (touchStartX - touchEndX > 50) {
                currentBox = (currentBox + 1) % totalBoxes;
                updateBoxes();
            } else if (touchEndX - touchStartX > 50) {
                currentBox = (currentBox - 1 + totalBoxes) % totalBoxes;
                updateBoxes();
            }
        });
    </script>
</body>
</html>
