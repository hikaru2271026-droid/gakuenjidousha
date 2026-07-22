<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>総合暗記＆記述式自己採点テストアプリ</title>
    <style>
        :root {
            --primary: #2563eb;
            --primary-hover: #1d4ed8;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-color: #1e293b;
            --text-muted: #64748b;
            --success: #16a34a;
            --danger: #dc2626;
            --border-color: #cbd5e1;
            --radius: 12px;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            padding: 16px;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 680px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 20px;
        }

        h1 {
            font-size: 1.4rem;
            color: var(--primary);
            margin-bottom: 6px;
        }

        .card {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 20px;
            margin-bottom: 16px;
        }

        .category-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
            gap: 10px;
            margin-top: 12px;
        }

        .btn {
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 12px;
            font-size: 0.95rem;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: background-color 0.2s, transform 0.1s;
        }

        .btn:hover {
            background-color: var(--primary-hover);
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
        }

        .btn-outline:hover {
            background-color: #eff6ff;
        }

        .btn-success { background-color: var(--success); }
        .btn-danger { background-color: var(--danger); }

        .progress-bar {
            height: 8px;
            background-color: #e2e8f0;
            border-radius: 4px;
            overflow: hidden;
            margin-bottom: 12px;
        }

        .progress-fill {
            height: 100%;
            background-color: var(--primary);
            width: 0%;
            transition: width 0.3s ease;
        }

        .question-title {
            font-size: 1.1rem;
            font-weight: bold;
            margin-bottom: 12px;
            line-height: 1.5;
        }

        .question-img-box {
            text-align: center;
            margin-bottom: 16px;
        }

        .question-img-box img {
            max-width: 100%;
            max-height: 280px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        textarea {
            width: 100%;
            height: 100px;
            padding: 12px;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            font-size: 1rem;
            resize: vertical;
            margin-bottom: 12px;
        }

        .answer-box {
            background-color: #f1f5f9;
            border-left: 4px solid var(--primary);
            padding: 12px;
            border-radius: 4px;
            margin-bottom: 16px;
            display: none;
        }

        .user-ans-display {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 8px;
            white-space: pre-wrap;
        }

        .correct-ans-display {
            font-size: 1.05rem;
            font-weight: bold;
            color: var(--text-color);
            white-space: pre-wrap;
        }

        .self-check-btns {
            display: flex;
            gap: 12px;
            margin-top: 12px;
        }

        .result-score {
            font-size: 2rem;
            font-weight: bold;
            text-align: center;
            margin: 16px 0;
            color: var(--primary);
        }

        .score-comment {
            text-align: center;
            color: var(--text-muted);
            margin-bottom: 20px;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>総合暗記・記述テスト</h1>
        <p style="font-size: 0.85rem; color: var(--text-muted);">自己採点＆単元選択対応アプリ</p>
    </header>

    <div id="category-card" class="card">
        <h2>学習する単元を選んでください</h2>
        <div class="category-grid">
            <button class="btn" onclick="startQuiz('工学1')">自動車工学 No.1</button>
            <button class="btn" onclick="startQuiz('工学2')">自動車工学 No.2</button>
            <button class="btn" onclick="startQuiz('工学3')">自動車工学 No.3</button>
            <button class="btn" onclick="startQuiz('工学4')">自動車工学 No.4</button>
            <button class="btn" onclick="startQuiz('工学5')">自動車工学 No.5</button>
            <button class="btn" onclick="startQuiz('工学6')">自動車工学 No.6</button>
            <button class="btn" onclick="startQuiz('力学')">自動車力学</button>
            <button class="btn" onclick="startQuiz('漢字')">国語・漢字</button>
            <button class="btn" onclick="startQuiz('旧国名')">旧国名(68国)</button>
            <button class="btn" onclick="startQuiz('十二支')">十二支</button>
            <button class="btn" onclick="startQuiz('月の異名')">月の異名</button>
            <button class="btn btn-outline" onclick="startQuiz('全問題')">🌟 全問題混ざり</button>
        </div>
    </div>

    <div id="quiz-card" class="card" style="display: none;">
        <div class="progress-bar"><div id="progress" class="progress-fill"></div></div>
        <div style="display: flex; justify-content: space-between; margin-bottom: 8px; color: var(--text-muted); font-size: 0.85rem;">
            <span id="quiz-cat-title">単元</span>
            <span id="quiz-count">問題 1/10</span>
        </div>

        <div id="question-text" class="question-title">問題文がここに表示されます</div>

        <div id="question-img-container" class="question-img-box" style="display: none;">
            <img id="question-img" src="" alt="問題画像">
        </div>

        <div id="input-section">
            <textarea id="user-input" placeholder="ここに回答を入力してください（空欄でも可）..."></textarea>
            <button class="btn" onclick="showAnswer()">答え合わせをする</button>
        </div>

        <div id="answer-section" class="answer-box">
            <div id="user-ans-text" class="user-ans-display">あなたの回答: </div>
            <div style="font-size: 0.8rem; color: var(--text-muted);">【模範解答】</div>
            <div id="correct-ans-text" class="correct-ans-display">正解データ</div>

            <p style="margin-top: 12px; font-weight: bold; font-size: 0.9rem;">自分の回答は合っていましたか？</p>
            <div class="self-check-btns">
                <button class="btn btn-success" onclick="recordSelfCheck(true)">⭕ 正解！</button>
                <button class="btn btn-danger" onclick="recordSelfCheck(false)">❌ 不正解...</button>
            </div>
        </div>
    </div>

    <div id="result-card" class="card" style="display: none;">
        <h2 style="text-align: center;">テスト結果</h2>
        <div id="final-score" class="result-score">0 / 0</div>
        <p id="score-comment" class="score-comment">お疲れ様でした！</p>

        <button id="retry-wrong-btn" class="btn btn-danger" style="margin-bottom: 10px; display: none;" onclick="retryWrongQuestions()">❌ 間違えた問題だけ再挑戦</button>
        <button class="btn btn-outline" onclick="showCategoryMenu()">単元選択画面に戻る</button>
    </div>
</div>

<script>
const allQuestions = [
    // 自動車工学 No.1
    { cat: '工学1', q: 'Q1. ブラシと整流子片の役割は何か。', a: '電流の流れる向きを変え、回転方向を常に一定に保つ役割' },
    { cat: '工学1', q: 'Q2. 1組のコイルで起電力を発生させる交流方式は何か。', a: '単相交流' },
    { cat: '工学1', q: 'Q3. 3組のコイルを組み合わせた交流方式は何か。', a: '三相交流' },
    { cat: '工学1', q: 'Q4. 正弦波交流における「最大値 / 実効値」の比率はいくらか。', a: '√2' },
    { cat: '工学1', q: 'Q5. 三相交流の各相の位相差（角度）はいくらか。', a: '2/3π [rad]（120度）' },
    { cat: '工学1', q: 'Q6. 三相交流におけるコイル間の配置角度はいくらか。', a: '2/3π [rad]（120度）' },
    { cat: '工学1', q: 'Q7. アルミ円盤の近くで磁石を動かすと円盤が追従して回転する現象を何というか。', a: 'アラゴの円盤' },
    { cat: '工学1', q: 'Q8. 磁束変化を打ち消す方向に発生する渦状の誘導電流を何というか。', a: '渦電流' },
    { cat: '工学1', q: 'Q9. 三相交流により自動的に生み出される磁界を何というか。', a: '回転磁界' },
    { cat: '工学1', q: 'Q10. 一次電池と二次電池の違いは何か。', a: '一次電池は一度しか使用できないが、二次電池は充電することで何度も使用できる' },
    { cat: '工学1', q: 'Q11. 金属のイオン化しやすさを表す尺度を何というか。', a: 'イオン化傾向' },
    { cat: '工学1', q: 'Q12. ボルタの電池において、亜鉛が解け出した際に発生するイオンの化学式は何か。', a: 'Zn²⁺' },
    { cat: '工学1', q: 'Q13. ボルタの電池の正極で引き寄せられ、気体化するイオンの化学式は何か。', a: 'H⁺' },
    { cat: '工学1', q: 'Q14. 12V鉛蓄電池において、セル（単電池）は直列に何個接続されているか。', a: '6個' },
    { cat: '工学1', q: 'Q15. 2.0Vのセルを6個直列接続したときの全体の電圧はいくらか。', a: '12V' },

    // 自動車工学 No.2
    { cat: '工学2', q: 'Q16. ガソリン50[L]で870[km]走行したときの燃料消費率[km/L]を求めよ。', a: '17.4 km/L' },
    { cat: '工学2', q: 'Q17. 3時間走行して燃料を13[L]消費したときの燃料消費率[L/h]を求めよ。', a: '4.33 L/h' },
    { cat: '工学2', q: 'Q18. 20[kWh]の電力で150[km]走行できる電気自動車の電費を求めよ。', a: '2.133' },
    { cat: '工学2', q: 'Q19. 電費が上記の電気自動車が350[km]走行する際に必要な電力量を求めよ。', a: '46.6 kWh' },
    { cat: '工学2', q: 'Q20. 電費が165[Wh/km]、バッテリ容量が60[kWh]の電気自動車は何[km]走行できるか。', a: '364 km' },
    { cat: '工学2', q: 'Q21. 1991年〜2011年まで使用されていた燃費測定方法の名称は何か。', a: '10・15モード' },
    { cat: '工学2', q: 'Q22. 2011年〜2017年夏まで使用されていた燃費測定方法の名称は何か。', a: 'JC08モード' },
    { cat: '工学2', q: 'Q23. WLTCモードで表記される3つの走行モードを全て答えよ。', a: '市街地モード / 郊外モード / 高速道路モード' },
    { cat: '工学2', q: 'Q24. 10・15モードからJC08モードへの変更による利点を説明せよ。', a: 'JC08モードでは、より細かい速度変化での測定にし、新たに冷えた状態からスタートする測定を加えたことにより、10・15モードに比べより実際の使用状況に近づけることができた点' },
    { cat: '工学2', q: 'Q25. JC08モードと比較したときのWLTCモードの利点を説明せよ。', a: '購入者のニーズに合わせた車種選択が3つの状況を基に計算しやすくなる点' },

    // 自動車工学 No.3
    { cat: '工学3', q: 'Q26. ハイブリッド自動車の動力源として、エンジンの他に使用されるものは何か。', a: 'モータ' },
    { cat: '工学3', q: 'Q27. モータがタイヤを駆動することで、エンジンが働く割合をどうできるか。', a: '減らす' },
    { cat: '工学3', q: 'Q28. シリーズハイブリッドの特徴を説明せよ。', a: 'エンジンを発電のみに使用し、モータを駆動と回生ブレーキのみに使用するシステム' },
    { cat: '工学3', q: 'Q29. パラレルハイブリッドの特徴を説明せよ。', a: 'エンジンとモータの両方を車輪の駆動に使用するシステム' },
    { cat: '工学3', q: 'Q30. シリーズパラレルハイブリッドの特徴を説明せよ。', a: '走行状況に応じてシリーズ方式とパラレル方式を使い分けたり、同時に作動させるシステム' },
    { cat: '工学3', q: 'Q31. プリウスの世代と関連事項の組合せで誤っているものはどれか。', a: '③' },
    { cat: '工学3', q: 'Q32. ハイブリッド自動車を使用する環境上のメリットを説明せよ。', a: 'エンジンを使う割合が下がったことにより、CO2 排出量が削減され環境に良い点' },
    { cat: '工学3', q: 'Q33. THSに関する説明文で誤っているものはどれか。', a: '②' },
    { cat: '工学3', q: 'Q34. 駐車時のハンドル操作を自動化する機能の名称は何か。', a: 'インテリジェントパーキングアシスト' },
    { cat: '工学3', q: 'Q35. 横滑り防止機能と電動パワーステアリングを統合制御する機能の名称は何か。', a: 'S-VSC' },
    { cat: '工学3', q: 'Q36. THS IIにおける燃費向上の理由を説明せよ。', a: 'モータが駆動することや、発電機として電気を生み出すことでガソリンの使用量が減り、燃費が向上する点' },

    // 自動車工学 No.4
    { cat: '工学4', q: 'Q37. 燃料電池自動車の燃料①は何か。', a: '水素' },
    { cat: '工学4', q: 'Q38. 燃料電池自動車において、燃料①を貯蔵する場所②は何か。', a: '水素タンク' },
    { cat: '工学4', q: 'Q39. 燃料電池へ供給され、燃料①と反応して発電する空気中の物質③は何か。', a: '酸素' },
    { cat: '工学4', q: 'Q40. トヨタの環境技術開発の基本方針①は何か。', a: '省エネルギー' },
    { cat: '工学4', q: 'Q41. トヨタの環境技術開発の基本方針②は何か。', a: '燃料多様化' },
    { cat: '工学4', q: 'Q42. トヨタの環境技術開発の基本方針③は何か。', a: '普及' },
    { cat: '工学4', q: 'Q43. FCEVが「究極のエコカー」と呼ばれる理由を排出物に着目して説明せよ。', a: '有害物質を排出せずに水のみを排出するため' },
    { cat: '工学4', q: 'Q44. FCスタック発電説明①（アノード供給物質）は何か。', a: '水素（H₂）' },
    { cat: '工学4', q: 'Q45. FCスタック発電説明②（膜を通過する物質）は何か。', a: 'プロトン（H⁺）' },
    { cat: '工学4', q: 'Q46. FCスタック発電説明③（外部回路を通る物質）は何か。', a: '電子（e⁻）' },
    { cat: '工学4', q: 'Q47. FCスタック発電説明④（カソード供給物質）は何か。', a: '酸素（O₂）' },
    { cat: '工学4', q: 'Q48. FCスタック発電説明⑤（排出生成物）は何か。', a: '水（H₂O）' },
    { cat: '工学4', q: 'Q49. 高圧水素タンクの断面構造A（最外層）の材質は何か。', a: 'ガラス繊維強化プラスチック' },
    { cat: '工学4', q: 'Q50. 高圧水素タンクの断面構造B（中間層）の材質は何か。', a: '炭素繊維強化プラスチック' },
    { cat: '工学4', q: 'Q51. 高圧水素タンクの断面構造C（最内層）の部材は何か。', a: '樹脂ライナー' },

    // 自動車工学 No.5
    { cat: '工学5', q: 'Q52. 電気自動車（BEV）の主なメリットを答えよ。', a: '二酸化炭素を排出しない、静かな走行、力強い発進、揺れが少ない' },
    { cat: '工学5', q: 'Q53. 電気自動車（BEV）の主なデメリットを答えよ。', a: '車両価格が高い、航続距離が短い' },
    { cat: '工学5', q: 'Q54. 電気自動車普及に向けたインフラ上の課題を1つ答えよ。', a: '全国的に不足のない充電ステーションの設置' },
    { cat: '工学5', q: 'Q55. V2Gとはどのような技術か説明せよ。', a: '電気自動車を蓄電池として活用し、電力会社のネットワークに接続し相互利用できる技術' },
    { cat: '工学5', q: 'Q56. 家や目的地など滞在する場面での充電方式を何というか。', a: '普通充電' },
    { cat: '工学5', q: 'Q57. 目的地への移動途中に継ぎ足しとして行う充電方式を何というか。', a: '急速充電' },
    { cat: '工学5', q: 'Q58. 充電技術に関する用語A（急速充電規格）は何か。', a: 'CHAdeMO' },
    { cat: '工学5', q: 'Q59. 充電技術に関する用語B（非接触給電）は何か。', a: 'ワイヤレス' },
    { cat: '工学5', q: 'Q60. 充電技術に関する用語C（課題となる待ち時間）は何か。', a: '無駄な時間' },
    { cat: '工学5', q: 'Q61. 充電技術に関する用語D（次世代送電網）は何か。', a: 'スマートグリッド' },

    // 自動車工学 No.6
    { cat: '工学6', q: 'Q62. 『Tank to Wheel』が対象とする工程の番号はどれか。', a: '⑧', img: 'image_2b1222.png' },
    { cat: '工学6', q: 'Q63. 『Well to Wheel』が対象とする工程の番号はどれか。', a: '④, ⑤, ⑥, ⑦, ⑧', img: 'image_2b1222.png' },
    { cat: '工学6', q: 'Q64. 『ライフサイクルアセスメント』が対象とする工程の番号はどれか。', a: '①, ②, ③, ④, ⑤, ⑥, ⑦, ⑧, ⑨', img: 'image_2b1222.png' },
    { cat: '工学6', q: 'Q65. ゼロエミッション車とは何か説明せよ。', a: 'BEVや、FCEVなどの温室効果ガスや、有害物質を走行時に排出しない車' },
    { cat: '工学6', q: 'Q66. 日本の発電量の約76%を占める発電方法は何か。', a: '火力発電' },
    { cat: '工学6', q: 'Q67. 火力発電のデメリットを発電時の排出物質に着目して説明せよ。', a: '二酸化炭素などの温室効果ガスを放出し、温暖化の一因となる点' },
    { cat: '工学6', q: 'Q68. 原子力発電が日本であまり盛んに行われていない理由を説明せよ。', a: '事故が発生した際に放射性物質が放たれてしまう危険性が高いため' },
    { cat: '工学6', q: 'Q69. 再生可能エネルギーを活用している発電方法の記号をすべて答えよ。', a: '②, ③' },
    { cat: '工学6', q: 'Q70. 水力発電（②）および太陽光発電（③）のデメリットをそれぞれ答えよ。', a: '②（水力発電） → ダムの建設が容易ではないこと / ③（太陽光発電） → 日照条件に効率が左右されること' },

    // 自動車力学
    { cat: '力学', q: '速度 80 km/h を m/s に換算しなさい。', a: '22.2 m/s' },
    { cat: '力学', q: '速度 35 m/s を km/h に換算しなさい。', a: '126 km/h' },
    { cat: '力学', q: '勾配 1% を角度 [°] に換算しなさい。', a: '0.57°' },
    { cat: '力学', q: '角度 40° を勾配 [%] に換算しなさい。', a: '83.9%' },
    { cat: '力学', q: '転がり抵抗 Rr を求めなさい。（車両重量 m=1500 kg, 転がり抵抗係数 μr=0.040）', a: '588 N' },
    { cat: '力学', q: '空気抵抗 Ra を求めなさい。（前面投影面積 A=3.50 m², 速度 v=80 km/h, 空気密度 ρ=1.225 kg/m³, 空気抵抗係数 Cd=0.55）', a: '521.8 N' },
    { cat: '力学', q: '勾配抵抗 Ri を求めなさい。（車両重量 m=1300 kg, 勾配 10%）', a: '1274 N' },
    { cat: '力学', q: '加速抵抗 Rac を求めなさい。（車両重量 m=1200 kg, 加速時間 t=10 s, 速度変化 60→100 km/h, 相当質量係数 δ=0.06）', a: '1413.3 N' },
    { cat: '力学', q: 'エンジントルク T を求めなさい。（出力 Pe=150 kW, 回転速度 n=3200 rpm）', a: '447.6 N·m' },
    { cat: '力学', q: '1速の総減速比 i を求めなさい。（変速比 im=4.413, 終減速比 ip=3.583）', a: '15.811' },
    { cat: '力学', q: '駆動力 F を求めなさい。（トルク T=448 N·m, 総減速比 i=15.811, 伝達効率 ηm=0.9, タイヤ有効半径 r=0.7 m）', a: '9105.8 N' },
    { cat: '力学', q: '空走距離を求めなさい。（速度 v0=100 km/h, 空走時間 t0=0.86 s）', a: '23.89 m' },
    { cat: '力学', q: '乾燥路面（μ=0.7）での停止距離を求めなさい。（速度 v0=60 km/h, 反応時間 t0=0.9 s）', a: '35.2 m' },
    { cat: '力学', q: '氷結路面（μ=0.1）での停止距離を求めなさい。（速度 v0=60 km/h, 反応時間 t0=0.9 s）', a: '156.5 m' },

    // 国語・漢字
    { cat: '漢字', q: '新しい【シヘイ】が発行された。', a: '紙幣' },
    { cat: '漢字', q: '【ヘイガイ】を取り除く。', a: '弊害' },
    { cat: '漢字', q: '悪口に【フンガイ】する。', a: '憤慨' },
    { cat: '漢字', q: '人類【フヘン】の原理。', a: '普遍' },
    { cat: '漢字', q: 'だれも【ヘンケン】を持たない。', a: '偏見' },
    { cat: '漢字', q: '【ボウセキ】工場で働く。', a: '紡績' },
    { cat: '漢字', q: 'ジュン【ボク】な人柄。', a: '朴' },
    { cat: '漢字', q: '【ホウキュウ】が上がった。', a: '俸給' },
    { cat: '漢字', q: '蛙の【カイボウ】の実験。', a: '解剖' },
    { cat: '漢字', q: '差別を【ボクメツ】する。', a: '撲滅' },
    { cat: '漢字', q: '【ほり】ばたの遊歩道を歩く。', a: '堀' },
    { cat: '漢字', q: '靴底が【マモウ】している。', a: '摩耗' },
    { cat: '漢字', q: '就職活動に【ホンソウ】する。', a: '奔走' },
    { cat: '漢字', q: '心に【メイキ】すべき言葉。', a: '銘記' },
    { cat: '漢字', q: '砥石で【ケンマ】する。', a: '研磨' },
    { cat: '漢字', q: '子どもに【セツジツ】する。', a: '切実' },
    { cat: '漢字', q: '【ヤッカイ】な問題が起きた。', a: '厄介' },
    { cat: '漢字', q: '【ユイツ】の手がかり。', a: '唯一' },
    { cat: '漢字', q: '【ユカイ】な話で盛り上がる。', a: '愉快' },
    { cat: '漢字', q: '軽挙【モウドウ】を慎む。', a: '妄動' },
    { cat: '漢字', q: '【ユウユウ】自適の生活。', a: '悠々' },
    { cat: '漢字', q: '【ラクノウ】が盛んな地域。', a: '酪農' },
    { cat: '漢字', q: '【ボンヨウ】な人ではない。', a: '凡庸' },
    { cat: '漢字', q: '【ユウヨ】期間を設定する。', a: '猶予' },
    { cat: '漢字', q: '【キンユウ】関係の仕事。', a: '金融' },
    { cat: '漢字', q: '全科目を【リシュー】する。', a: '履修' },
    { cat: '漢字', q: '銅に希【リュウサン】を加える。', a: '硫酸' },
    { cat: '漢字', q: '【ゲリ】の症状が治まる。', a: '下痢' },
    { cat: '漢字', q: '【センリコウ】を投稿した。', a: '川柳' },
    { cat: '漢字', q: '【リュウトウ】蛇尾に終わる。', a: '竜頭' },
    { cat: '漢字', q: '【ルイシン】課税制度。', a: '累進' },
    { cat: '漢字', q: '月末に【リョウヒ】を支払う。', a: '寮費' },
    { cat: '漢字', q: 'そとの【わく】の色を変える。', a: '外枠' },
    { cat: '漢字', q: '【ソウワイ】の疑いがある。', a: '贈賄' },
    { cat: '漢字', q: '資料を【ヘンレイ】する。', a: '返戻' },
    { cat: '漢字', q: '両者一歩も【ゆず】らない。', a: '譲' },
    { cat: '漢字', q: '副班長は班長を【ホサ】する。', a: '補佐' },
    { cat: '漢字', q: '【なわ】とびをして遊ぶ。', a: '縄' },
    { cat: '漢字', q: '佐渡島は【にいがた】県にある。', a: '新潟' },
    { cat: '漢字', q: '【ユウショク】に包まれる。', a: '憂色' },
    { cat: '漢字', q: '【読み】 耳鼻咽喉 科に通う。', a: 'じびいんこう' },
    { cat: '漢字', q: '【オンリョウ】を取り払う。', a: '怨霊' },
    { cat: '漢字', q: '【イケイ】の念を抱く。', a: '畏敬' },
    { cat: '漢字', q: '先生に【アイサツ】をする。', a: '挨拶' },
    { cat: '漢字', q: '手紙に【あてさき】を書く。', a: '宛先' },
    { cat: '漢字', q: '【読み】 顎 が落ちるほどの味。', a: 'あご' },
    { cat: '漢字', q: '取り壊したビルの【ザンガイ】。', a: '残骸' },
    { cat: '漢字', q: '【ダンガイ】のへりに立つ。', a: '断崖' },
    { cat: '漢字', q: '戦いの【ひぶた】を切る。', a: '火蓋' },
    { cat: '漢字', q: '【カコク】な環境にも耐えた。', a: '過酷' },
    { cat: '漢字', q: '【読み】 葛藤 が生じる。', a: 'かっとう' },
    { cat: '漢字', q: '故郷に【にしき】を飾る。', a: '錦' },
    { cat: '漢字', q: '壁に【キレツ】が入る。', a: '亀裂' },
    { cat: '漢字', q: '【キンキ】地方の天気予報。', a: '近畿' },
    { cat: '漢字', q: '【カンコク】へ旅行に行く。', a: '韓国' },
    { cat: '漢字', q: '【読み】 滑稽 な仕草。', a: 'こっけい' },
    { cat: '漢字', q: '絶滅が【キグ】される。', a: '危惧' },
    { cat: '漢字', q: '【キンコ】刑に処される。', a: '禁錮' },
    { cat: '漢字', q: '板の【すきま】を埋める。', a: '隙間' },
    { cat: '漢字', q: '【モウコ】のように猛烈な勢い。', a: '猛虎' },
    { cat: '漢字', q: '【読み】 閉塞 感の漂う時代。', a: 'へいそく' },
    { cat: '漢字', q: '【メイサツ】を訪ねる。', a: '名刹' },
    { cat: '漢字', q: '【コウバイ】のきつい坂道。', a: '勾配' },
    { cat: '漢字', q: '【コンセキ】を残さない。', a: '痕跡' },
    { cat: '漢字', q: '【ザセツ】を経験する。', a: '挫折' },
    { cat: '漢字', q: '【読み】 真摯 に取り組む。', a: 'しんし' },
    { cat: '漢字', q: '挑戦者を【イッシュウ】した。', a: '一蹴' },
    { cat: '漢字', q: '【シイ】的な判断を下す。', a: '恣意' },
    { cat: '漢字', q: '上司から【シッセキ】を受ける。', a: '叱責' },
    { cat: '漢字', q: '【ザンシン】なデザイン。', a: '斬新' },
    { cat: '漢字', q: '【読み】 羨望 のまなざし。', a: 'せんぼう' },
    { cat: '漢字', q: '【シンセキ】一同が集まる。', a: '親戚' },
    { cat: '漢字', q: '危機感に【カクセイ】する。', a: '覚醒' },
    { cat: '漢字', q: '【チョウジリ】を合わせる。', a: '帳尻' },
    { cat: '漢字', q: '山の【すその】が広がる。', a: '裾野' },

    // 旧国名
    { cat: '旧国名', q: '現在の京都府南部にあたる旧国名は何か。', a: '山城' },
    { cat: '旧国名', q: '現在の奈良県にあたる旧国名は何か。', a: '大和' },
    { cat: '旧国名', q: '現在の大阪府東部にあたる旧国名は何か。', a: '河内' },
    { cat: '旧国名', q: '現在の大阪府南部にあたる旧国名は何か。', a: '和泉' },
    { cat: '旧国名', q: '現在の大阪府北部・兵庫県東部にあたる旧国名は何か。', a: '摂津' },
    { cat: '旧国名', q: '現在の三重県西部にあたる旧国名は何か。', a: '伊賀' },
    { cat: '旧国名', q: '現在の三重県中北部にあたる旧国名は何か。', a: '伊勢' },
    { cat: '旧国名', q: '現在の三重県志摩半島にあたる旧国名は何か。', a: '志摩' },
    { cat: '旧国名', q: '現在の愛知県西部（左側）にあたる旧国名は何か。', a: '尾張' },
    { cat: '旧国名', q: '現在の愛知県東部（右側）にあたる旧国名は何か。', a: '三河' },
    { cat: '旧国名', q: '現在の静岡県西部にあたる旧国名は何か。', a: '遠江' },
    { cat: '旧国名', q: '現在の静岡県中部にあたる旧国名は何か。', a: '駿河' },
    { cat: '旧国名', q: '現在の静岡県伊豆半島にあたる旧国名は何か。', a: '伊豆' },
    { cat: '旧国名', q: '現在の山梨県にあたる旧国名は何か。', a: '甲斐' },
    { cat: '旧国名', q: '現在の神奈川県（横浜・川崎・相模原など）にあたる旧国名は何か。', a: '相模' },
    { cat: '旧国名', q: '現在の東京都・埼玉県・神奈川県東部にあたる旧国名は何か。', a: '武蔵' },
    { cat: '旧国名', q: '現在の千葉県南部（房総半島南部）にあたる旧国名は何か。', a: '安房' },
    { cat: '旧国名', q: '現在の千葉県中部にあたる旧国名は何か。', a: '上総' },
    { cat: '旧国名', q: '現在の千葉県北部・茨城県西部にあたる旧国名は何か。', a: '下総' },
    { cat: '旧国名', q: '現在の茨城県にあたる旧国名は何か。', a: '常陸' },
    { cat: '旧国名', q: '現在の滋賀県にあたる旧国名は何か。', a: '近江' },
    { cat: '旧国名', q: '現在の岐阜県南部にあたる旧国名は何か。', a: '美濃' },
    { cat: '旧国名', q: '現在の岐阜県北部にあたる旧国名は何か。', a: '飛騨' },
    { cat: '旧国名', q: '現在の長野県にあたる旧国名は何か。', a: '信濃' },
    { cat: '旧国名', q: '現在の群馬県にあたる旧国名は何か。', a: '上野' },
    { cat: '旧国名', q: '現在の栃木県にあたる旧国名は何か。', a: '下野' },
    { cat: '旧国名', q: '現在の青森・岩手・宮城・福島県にあたる旧国名は何か。', a: '陸奥' },
    { cat: '旧国名', q: '現在の秋田県・山形県にあたる旧国名は何か。', a: '出羽' },
    { cat: '旧国名', q: '現在の福井県嶺南（南部）にあたる旧国名は何か。', a: '若狭' },
    { cat: '旧国名', q: '現在の福井県嶺北（北部）にあたる旧国名は何か。', a: '越前' },
    { cat: '旧国名', q: '現在の石川県南部にあたる旧国名は何か。', a: '加賀' },
    { cat: '旧国名', q: '現在の石川県能登半島にあたる旧国名は何か。', a: '能登' },
    { cat: '旧国名', q: '現在の富山県にあたる旧国名は何か。', a: '越中' },
    { cat: '旧国名', q: '現在の新潟県本土にあたる旧国名は何か。', a: '越後' },
    { cat: '旧国名', q: '現在の新潟県佐渡島にあたる旧国名は何か。', a: '佐渡' },
    { cat: '旧国名', q: '現在の京都府中部・兵庫県東部にあたる旧国名は何か。', a: '丹波' },
    { cat: '旧国名', q: '現在の京都府北部にあたる旧国名は何か。', a: '丹後' },
    { cat: '旧国名', q: '現在の兵庫県北部にあたる旧国名は何か。', a: '但馬' },
    { cat: '旧国名', q: '現在の鳥取県東部にあたる旧国名は何か。', a: '因幡' },
    { cat: '旧国名', q: '現在の鳥取県西部にあたる旧国名は何か。', a: '伯耆' },
    { cat: '旧国名', q: '現在の島根県東部にあたる旧国名は何か。', a: '出雲' },
    { cat: '旧国名', q: '現在の島根県西部にあたる旧国名は何か。', a: '石見' },
    { cat: '旧国名', q: '現在の島根県隠岐諸島にあたる旧国名は何か。', a: '隠岐' },
    { cat: '旧国名', q: '現在の兵庫県南西部にあたる旧国名は何か。', a: '播磨' },
    { cat: '旧国名', q: '現在の岡山県北部にあたる旧国名は何か。', a: '美作' },
    { cat: '旧国名', q: '現在の岡山県南東部にあたる旧国名は何か。', a: '備前' },
    { cat: '旧国名', q: '現在の岡山県西部にあたる旧国名は何か。', a: '備中' },
    { cat: '旧国名', q: '現在の広島県東部にあたる旧国名は何か。', a: '備後' },
    { cat: '旧国名', q: '現在の広島県西部にあたる旧国名は何か。', a: '安芸' },
    { cat: '旧国名', q: '現在の山口県東部にあたる旧国名は何か。', a: '周防' },
    { cat: '旧国名', q: '現在の山口県西部にあたる旧国名は何か。', a: '長門' },
    { cat: '旧国名', q: '現在の和歌山県・三重県南部にあたる旧国名は何か。', a: '紀伊' },
    { cat: '旧国名', q: '現在の兵庫県淡路島にあたる旧国名は何か。', a: '淡路' },
    { cat: '旧国名', q: '現在の徳島県にあたる旧国名は何か。', a: '阿波' },
    { cat: '旧国名', q: '現在の香川県にあたる旧国名は何か。', a: '讃岐' },
    { cat: '旧国名', q: '現在の愛媛県にあたる旧国名は何か。', a: '伊予' },
    { cat: '旧国名', q: '現在の高知県にあたる旧国名は何か。', a: '土佐' },
    { cat: '旧国名', q: '現在の福岡県西北部にあたる旧国名は何か。', a: '筑前' },
    { cat: '旧国名', q: '現在の福岡県南部にあたる旧国名は何か。', a: '筑後' },
    { cat: '旧国名', q: '現在の福岡県東部・大分県北部にあたる旧国名は何か。', a: '豊前' },
    { cat: '旧国名', q: '現在の大分県にあたる旧国名は何か。', a: '豊後' },
    { cat: '旧国名', q: '現在の佐賀県・長崎県（離島除く）にあたる旧国名は何か。', a: '肥前' },
    { cat: '旧国名', q: '現在の熊本県にあたる旧国名は何か。', a: '肥後' },
    { cat: '旧国名', q: '現在の宮崎県にあたる旧国名は何か。', a: '日向' },
    { cat: '旧国名', q: '現在の鹿児島県東部にあたる旧国名は何か。', a: '大隅' },
    { cat: '旧国名', q: '現在の鹿児島県西部にあたる旧国名は何か。', a: '薩摩' },
    { cat: '旧国名', q: '現在の長崎県壱岐島にあたる旧国名は何か。', a: '壱岐' },
    { cat: '旧国名', q: '現在の長崎県対馬にあたる旧国名は何か。', a: '対馬' },

    // 十二支
    { cat: '十二支', q: '十二支の 1 番目は何か。', a: '子' },
    { cat: '十二支', q: '十二支の 2 番目は何か。', a: '丑' },
    { cat: '十二支', q: '十二支の 3 番目は何か。', a: '寅' },
    { cat: '十二支', q: '十二支の 4 番目は何か。', a: '卯' },
    { cat: '十二支', q: '十二支の 5 番目は何か。', a: '辰' },
    { cat: '十二支', q: '十二支の 6 番目は何か。', a: '巳' },
    { cat: '十二支', q: '十二支の 7 番目は何か。', a: '午' },
    { cat: '十二支', q: '十二支の 8 番目は何か。', a: '未' },
    { cat: '十二支', q: '十二支の 9 番目は何か。', a: '申' },
    { cat: '十二支', q: '十二支の 10 番目は何か。', a: '酉' },
    { cat: '十二支', q: '十二支の 11 番目は何か。', a: '戌' },
    { cat: '十二支', q: '十二支の 12 番目は何か。', a: '亥' },

    // 月の異名
    { cat: '月の異名', q: '1月の異名は何か。', a: '睦月' },
    { cat: '月の異名', q: '2月の異名は何か。', a: '如月' },
    { cat: '月の異名', q: '3月の異名は何か。', a: '弥生' },
    { cat: '月の異名', q: '4月の異名は何か。', a: '卯月' },
    { cat: '月の異名', q: '5月の異名は何か。', a: '皐月' },
    { cat: '月の異名', q: '6月の異名は何か。', a: '水無月' },
    { cat: '月の異名', q: '7月の異名は何か。', a: '文月' },
    { cat: '月の異名', q: '8月の異名は何か。', a: '葉月' },
    { cat: '月の異名', q: '9月の異名は何か。', a: '長月' },
    { cat: '月の異名', q: '10月の異名は何か。', a: '神無月' },
    { cat: '月の異名', q: '11月の異名は何か。', a: '霜月' },
    { cat: '月の異名', q: '12月の異名は何か。', a: '師走' }
];

let currentQuestions = [];
let currentIndex = 0;
let score = 0;
let wrongQuestions = [];

function startQuiz(category) {
    if (category === '全問題') {
        currentQuestions = [...allQuestions].sort(() => Math.random() - 0.5);
    } else {
        currentQuestions = allQuestions.filter(q => q.cat === category);
    }

    currentIndex = 0;
    score = 0;
    wrongQuestions = [];

    document.getElementById('category-card').style.display = 'none';
    document.getElementById('result-card').style.display = 'none';
    document.getElementById('quiz-card').style.display = 'block';

    showQuestion();
}

function showQuestion() {
    const q = currentQuestions[currentIndex];
    document.getElementById('quiz-cat-title').innerText = `単元: ${q.cat}`;
    document.getElementById('quiz-count').innerText = `問題 ${currentIndex + 1} / ${currentQuestions.length}`;
    document.getElementById('question-text').innerText = q.q;

    // 画像の表示・非表示制御
    const imgContainer = document.getElementById('question-img-container');
    const imgTag = document.getElementById('question-img');
    if (q.img) {
        imgTag.src = q.img;
        imgContainer.style.display = 'block';
    } else {
        imgContainer.style.display = 'none';
    }

    // プログレスバー更新
    const progressPercent = ((currentIndex) / currentQuestions.length) * 100;
    document.getElementById('progress').style.width = `${progressPercent}%`;

    // 表示リセット
    document.getElementById('user-input').value = '';
    document.getElementById('input-section').style.display = 'block';
    document.getElementById('answer-section').style.display = 'none';
}

function showAnswer() {
    const userAns = document.getElementById('user-input').value.trim();
    const currentQ = currentQuestions[currentIndex];

    document.getElementById('user-ans-text').innerText = `あなたの回答: ${userAns !== '' ? userAns : '(未入力)'}`;
    document.getElementById('correct-ans-text').innerText = currentQ.a;

    document.getElementById('input-section').style.display = 'none';
    document.getElementById('answer-section').style.display = 'block';
}

function recordSelfCheck(isCorrect) {
    if (isCorrect) {
        score++;
    } else {
        wrongQuestions.push(currentQuestions[currentIndex]);
    }

    currentIndex++;

    if (currentIndex < currentQuestions.length) {
        showQuestion();
    } else {
        showResults();
    }
}

function showResults() {
    document.getElementById('quiz-card').style.display = 'none';
    document.getElementById('result-card').style.display = 'block';

    const total = currentQuestions.length;
    document.getElementById('final-score').innerText = `${score} / ${total}`;

    const retryBtn = document.getElementById('retry-wrong-btn');
    if (wrongQuestions.length > 0) {
        retryBtn.innerText = `❌ 間違えた ${wrongQuestions.length} 問だけ再挑戦`;
        retryBtn.style.display = 'block';
        document.getElementById('score-comment').innerText = '間違えた問題を復習しましょう！';
    } else {
        retryBtn.style.display = 'none';
        document.getElementById('score-comment').innerText = '🏆 全問正解！素晴らしいです！';
    }
}

function retryWrongQuestions() {
    currentQuestions = [...wrongQuestions];
    currentIndex = 0;
    score = 0;
    wrongQuestions = [];

    document.getElementById('result-card').style.display = 'none';
    document.getElementById('quiz-card').style.display = 'block';

    showQuestion();
}

function showCategoryMenu() {
    document.getElementById('result-card').style.display = 'none';
    document.getElementById('category-card').style.display = 'block';
}
</script>
</body>
</html>
