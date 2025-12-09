<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SWPL Cricket Scoreboard - Live Display</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Chart.js for Statistics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-database-compat.js"></script>
    <script>
      const firebaseConfig = {
        apiKey: "AIzaSyB3BHYtXbNoZuqFb6xtqLELnN7hEczTAmQ",
        authDomain: "mycontrolpanel-cade5.firebaseapp.com",
        databaseURL: "https://mycontrolpanel-cade5-default-rtdb.firebaseio.com",
        projectId: "mycontrolpanel-cade5",
        storageBucket: "mycontrolpanel-cade5.firebasestorage.app",
        messagingSenderId: "1029963828166",
        appId: "1:1029963828166:web:010e5f8e3f92f1322f00c7",
        measurementId: "G-SECPJ665RK"
      };

      firebase.initializeApp(firebaseConfig);
      const database = firebase.database();
    </script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            background: #000;
            color: white;
            min-height: 100vh;
            overflow: hidden;
        }
        
        .scoreboard-container {
            width: 100%;
            height: 100vh;
            position: relative;
            background: linear-gradient(135deg, #0a0a2a 0%, #1a1a40 100%);
        }
        
        /* ট্যাব মেনু */
        .tab-menu {
            display: flex;
            background: rgba(255, 255, 255, 0.1);
            padding: 0 20px;
            border-bottom: 2px solid #283593;
        }
        
        .tab-button {
            flex: 1;
            background: transparent;
            border: none;
            color: #ccc;
            padding: 15px 20px;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-bottom: 3px solid transparent;
        }
        
        .tab-button:hover {
            background: rgba(255, 255, 255, 0.05);
            color: white;
        }
        
        .tab-button.active {
            background: rgba(255, 255, 255, 0.1);
            color: #ffd700;
            border-bottom: 3px solid #ffd700;
        }
        
        .tab-content {
            display: none;
            height: calc(100vh - 160px);
            overflow-y: auto;
            padding: 20px;
        }
        
        .tab-content.active {
            display: block;
        }
        
        /* মেইন স্কোর ট্যাব */
        .main-tab-content {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        /* হেডার সেকশন */
        .header-section {
            background: linear-gradient(90deg, #1a237e 0%, #283593 50%, #1a237e 100%);
            padding: 15px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
            border-bottom: 4px solid #ffd700;
        }
        
        .tournament-title {
            font-size: 3.5rem;
            font-weight: 900;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: white;
            text-shadow: 
                0 0 10px rgba(255, 215, 0, 0.8),
                0 0 20px rgba(255, 215, 0, 0.6),
                0 0 30px rgba(255, 215, 0, 0.4);
            animation: glow 2s ease-in-out infinite alternate;
            margin-bottom: 5px;
        }
        
        @keyframes glow {
            from {
                text-shadow: 
                    0 0 10px rgba(255, 215, 0, 0.8),
                    0 0 20px rgba(255, 215, 0, 0.6),
                    0 0 30px rgba(255, 215, 0, 0.4);
            }
            to {
                text-shadow: 
                    0 0 15px rgba(255, 215, 0, 1),
                    0 0 25px rgba(255, 215, 0, 0.8),
                    0 0 35px rgba(255, 215, 0, 0.6),
                    0 0 45px rgba(255, 215, 0, 0.4);
            }
        }
        
        .tournament-subtitle {
            font-size: 1.2rem;
            font-weight: 600;
            color: #ffd700;
            letter-spacing: 1px;
        }
        
        /* ম্যাচ ইনফো */
        .match-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, 0.3);
            padding: 10px 30px;
            border-bottom: 2px solid #283593;
        }
        
        .team-names {
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }
        
        .vs-text {
            color: #ffd700;
            margin: 0 20px;
            font-size: 1.5rem;
        }
        
        .batting-team-display {
            font-size: 1.3rem;
            color: #4CAF50;
            font-weight: 700;
            background: rgba(76, 175, 80, 0.2);
            padding: 8px 20px;
            border-radius: 20px;
            animation: pulse 2s infinite;
        }
        
        .match-status {
            background: #4CAF50;
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 1.1rem;
            animation: statusPulse 2s infinite;
        }
        
        @keyframes statusPulse {
            0% { opacity: 1; }
            50% { opacity: 0.8; }
            100% { opacity: 1; }
        }
        
        /* ✅ বিশাল রান ডিসপ্লে - বিশেষ এনিমেশন সহ */
        .big-score-display {
            background: linear-gradient(135deg, #c2185b 0%, #e91e63 100%);
            border-radius: 25px;
            padding: 40px 30px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.6);
            border: 5px solid #ff80ab;
            position: relative;
            overflow: hidden;
            text-align: center;
            animation: borderGlow 3s infinite alternate;
            min-height: 400px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        /* সিক্স এনিমেশন */
        .six-animation {
            background: linear-gradient(135deg, #ffd700 0%, #ff9800 100%);
            animation: sixGlow 1s ease-in-out;
        }
        
        @keyframes sixGlow {
            0% { 
                transform: scale(1);
                box-shadow: 0 0 0 rgba(255, 215, 0, 0);
            }
            50% { 
                transform: scale(1.1);
                box-shadow: 0 0 50px rgba(255, 215, 0, 0.8),
                           0 0 100px rgba(255, 215, 0, 0.6);
            }
            100% { 
                transform: scale(1);
                box-shadow: 0 0 0 rgba(255, 215, 0, 0);
            }
        }
        
        /* উইকেট এনিমেশন */
        .wicket-animation {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
            animation: wicketShake 1s ease-in-out;
        }
        
        @keyframes wicketShake {
            0%, 100% { transform: translateX(0); }
            10%, 30%, 50%, 70%, 90% { transform: translateX(-5px); }
            20%, 40%, 60%, 80% { transform: translateX(5px); }
        }
        
        /* ফোর এনিমেশন */
        .four-animation {
            background: linear-gradient(135deg, #2196F3 0%, #1976D2 100%);
            animation: fourPulse 1s ease-in-out;
        }
        
        @keyframes fourPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .big-score-title {
            font-size: 2.5rem;
            color: white;
            margin-bottom: 20px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        
        /* ✅ রানের ফন্ট আরও বিশাল করে */
        .score-container {
            display: flex;
            justify-content: center;
            align-items: baseline;
            margin-bottom: 5px;
        }
        
        .big-score-value {
            font-size: 22rem; /* ✅ আরও বিশাল করা হয়েছে */
            font-weight: 900;
            color: white;
            line-height: 0.8;
            animation: scorePulse 0.5s ease-out;
            text-shadow: 
                0 5px 15px rgba(0, 0, 0, 0.5),
                0 10px 30px rgba(0, 0, 0, 0.4),
                0 15px 45px rgba(0, 0, 0, 0.3);
            letter-spacing: -10px;
        }
        
        .big-score-wickets {
            font-size: 8rem; /* উইকেট ফন্ট বড় করা */
            font-weight: 800;
            color: white;
            opacity: 0.9;
            margin-left: 15px;
            text-shadow: 
                0 3px 10px rgba(0, 0, 0, 0.4),
                0 6px 20px rgba(0, 0, 0, 0.3);
        }
        
        @keyframes scorePulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .big-score-overs {
            font-size: 3rem;
            font-weight: 700;
            color: white;
            margin-bottom: 5px;
            opacity: 0.9;
        }
        
        /* ✅ Run Rate ছোট করা */
        .big-score-runrate {
            font-size: 1.8rem; /* ✅ ছোট করা হয়েছে */
            font-weight: 600;
            color: white;
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 20px;
            border-radius: 15px;
            display: inline-block;
            margin-top: 10px;
        }
        
        .wickets-badge {
            position: absolute;
            top: 20px;
            right: 20px;
            background: #ff5252;
            color: white;
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 1.5rem;
            font-weight: 700;
            animation: badgePulse 1.5s infinite;
        }
        
        @keyframes badgePulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .innings-badge {
            position: absolute;
            top: 20px;
            left: 20px;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 1.5rem;
            font-weight: 700;
        }
        
        /* টার্গেট ডিসপ্লে */
        .target-display-box {
            background: linear-gradient(135deg, #0d47a1 0%, #1565c0 100%);
            border-radius: 20px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(13, 71, 161, 0.4);
            border: 3px solid #64b5f6;
            animation: targetPulse 2s infinite alternate;
        }
        
        @keyframes targetPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.02); }
        }
        
        .target-title {
            font-size: 2rem;
            color: white;
            margin-bottom: 15px;
            font-weight: 800;
        }
        
        .target-value {
            font-size: 5rem;
            font-weight: 900;
            color: #bbdefb;
            text-shadow: 3px 3px 5px rgba(0,0,0,0.7);
            margin-bottom: 15px;
        }
        
        .target-info {
            font-size: 1.8rem;
            color: white;
            background: linear-gradient(135deg, #ff9800 0%, #ff5722 100%);
            padding: 15px 20px;
            border-radius: 15px;
            font-weight: 800;
            margin-bottom: 12px;
            box-shadow: 0 5px 15px rgba(255, 87, 34, 0.3);
            text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
            animation: targetInfoPulse 2s infinite alternate;
        }
        
        @keyframes targetInfoPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.03); }
        }
        
        .target-details {
            font-size: 2.5rem;
            font-weight: 900;
            color: white;
            background: linear-gradient(135deg, #4CAF50 0%, #2E7D32 100%);
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(76, 175, 80, 0.4);
            text-align: center;
            margin-top: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            animation: targetDetailsGlow 2s infinite alternate;
            border: 3px solid #81c784;
        }
        
        @keyframes targetDetailsGlow {
            0% {
                box-shadow: 0 8px 20px rgba(76, 175, 80, 0.4),
                            0 0 10px rgba(76, 175, 80, 0.2);
            }
            100% {
                box-shadow: 0 8px 25px rgba(76, 175, 80, 0.6),
                            0 0 20px rgba(76, 175, 80, 0.4),
                            0 0 30px rgba(76, 175, 80, 0.2);
            }
        }
        
        /* ম্যাচ রেজাল্ট */
        .match-result-display {
            background: linear-gradient(135deg, #ff9800 0%, #ff5722 100%);
            border-radius: 20px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(255, 87, 34, 0.4);
            border: 3px solid #ffcc80;
            animation: resultPulse 1s infinite alternate;
        }
        
        @keyframes resultPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.03); }
        }
        
        /* ✅ প্লেয়ার সেকশন - Batsman 1/2 লেখা সরানো হয়েছে */
        .players-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }
        
        .player-box {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .player-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        /* ✅ Batsman 1/2 লেখা সরানো */
        .player-title {
            font-size: 1.2rem;
            color: #ffd700;
            font-weight: 700;
            visibility: hidden; /* লেবেল লুকানো */
        }
        
        .player-name-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .player-name {
            font-size: 2rem; /* নামের ফন্ট বড় করা হয়েছে */
            font-weight: 700;
            color: white;
            text-align: center;
            flex-grow: 1;
        }
        
        /* ✅ Strike লেখা নামের ডানদিকে */
        .strike-badge {
            background: #ff5722;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 1rem;
            font-weight: 700;
            animation: strikerBlink 1s infinite;
            margin-left: 10px;
        }
        
        @keyframes strikerBlink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }
        
        .player-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            text-align: center;
        }
        
        .stat-item {
            background: rgba(0, 0, 0, 0.3);
            padding: 10px;
            border-radius: 10px;
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: #aaa;
            margin-bottom: 5px;
        }
        
        .stat-value {
            font-size: 2.5rem; /* ডাটার ফন্ট বড় করা হয়েছে */
            font-weight: 700;
            color: white;
        }
        
        /* রাইট প্যানেল */
        .right-panel {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        /* বোলার সেকশন - নাম ছোট, ডাটা বড় */
        .bowler-section {
            background: linear-gradient(135deg, #00838f 0%, #0097a7 100%);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 20px rgba(0, 131, 143, 0.3);
        }
        
        .bowler-title {
            font-size: 1.5rem;
            color: white;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .bowler-name {
            font-size: 1.8rem; /* নামের ফন্ট ছোট রাখা হয়েছে */
            font-weight: 700;
            color: white;
            text-align: center;
            margin-bottom: 20px;
        }
        
        .bowler-info {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            text-align: center;
        }
        
        .bowler-stat {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
        }
        
        .bowler-stat-label {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 5px;
        }
        
        .bowler-stat-value {
            font-size: 2.5rem; /* ডাটার ফন্ট বড় করা হয়েছে */
            font-weight: 700;
            color: white;
        }
        
        /* শেষ ৬ বলের ডিসপ্লে */
        .recent-balls-section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 25px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .recent-balls-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .recent-balls-container {
            display: grid;
            grid-template-columns: repeat(6, 1fr); /* ৬ বল */
            gap: 10px;
            text-align: center;
        }
        
        .ball-item {
            background: rgba(0, 0, 0, 0.3);
            padding: 15px 5px;
            border-radius: 10px;
            border: 2px solid transparent;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        
        .ball-item.latest {
            border-color: #4CAF50;
            animation: ballPulse 1s infinite;
        }
        
        @keyframes ballPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .ball-item.wicket {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
        }
        
        .ball-item.four {
            background: linear-gradient(135deg, #3949ab 0%, #3f51b5 100%);
        }
        
        .ball-item.six {
            background: linear-gradient(135deg, #c2185b 0%, #e91e63 100%);
        }
        
        .ball-item.wide {
            background: linear-gradient(135deg, #1976d2 0%, #2196f3 100%);
        }
        
        .ball-item.noball {
            background: linear-gradient(135deg, #f57c00 0%, #ff9800 100%);
        }
        
        .ball-number {
            position: absolute;
            top: 5px;
            left: 5px;
            font-size: 0.7rem;
            color: rgba(255, 255, 255, 0.7);
        }
        
        .ball-value {
            font-size: 1.8rem;
            font-weight: 800;
            color: white;
            margin-bottom: 5px;
        }
        
        .ball-type {
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.8);
            text-transform: uppercase;
        }
        
        /* রিসেন্ট অ্যাকটিভিটি */
        .recent-activity {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 25px;
            flex-grow: 1;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .activity-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
        }
        
        .activity-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
            max-height: 200px;
            overflow-y: auto;
            padding-right: 10px;
        }
        
        .activity-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid #4CAF50;
            animation: slideIn 0.3s ease;
        }
        
        @keyframes slideIn {
            from { transform: translateX(-100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        .activity-runs {
            font-size: 1.2rem;
            font-weight: 700;
            color: #4CAF50;
        }
        
        .activity-player {
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* স্ট্যাটিস্টিক্স ট্যাব স্টাইল */
        .stats-tab-content {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .stats-section {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .stats-title {
            font-size: 1.5rem;
            color: #ffd700;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 700;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
            padding-bottom: 10px;
        }
        
        /* ✅ Best Performers টেবিল কন্টেইনার */
        .best-performers-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .best-batsmen-table, .best-bowlers-table {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid rgba(255, 215, 0, 0.2);
        }
        
        .table-header {
            color: #ffd700;
            font-size: 1.3rem;
            font-weight: 700;
            text-align: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        .performers-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .performer-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 15px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            margin-bottom: 8px;
        }
        
        .performer-name {
            font-size: 1.2rem;
            font-weight: 600;
            color: white;
            flex: 1;
        }
        
        .performer-stats {
            font-size: 1.1rem;
            color: #ffd700;
            font-weight: 700;
        }
        
        /* ✅ 2nd Innings Best Performers */
        .second-innings-performers {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
        }
        
        .stat-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        
        .stat-card-title {
            font-size: 1rem;
            color: #aaa;
            margin-bottom: 10px;
        }
        
        .stat-card-value {
            font-size: 2rem;
            font-weight: 700;
            color: white;
        }
        
        /* নতুন ট্যাব স্টাইলস */
        
        /* উপসেকশন টাইটেল */
        .subsection-title {
            color: #ffd700;
            font-size: 1.5rem;
            font-weight: 700;
            margin: 25px 0 15px 0;
            padding-bottom: 10px;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        /* টেবিল স্টাইলস */
        .batsmen-table-container, .bowlers-table-container {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            overflow-x: auto;
            margin-bottom: 30px;
        }
        
        .batsmen-table, .bowlers-table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .batsmen-table th, .bowlers-table th {
            background: rgba(255, 215, 0, 0.2);
            color: #ffd700;
            padding: 15px;
            text-align: left;
            font-weight: 700;
            border-bottom: 2px solid rgba(255, 215, 0, 0.3);
        }
        
        .batsmen-table td, .bowlers-table td {
            padding: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .batsmen-table tr:hover, .bowlers-table tr:hover {
            background: rgba(255, 255, 255, 0.05);
        }
        
        .status-batting {
            background: #4CAF50;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-out {
            background: #f44336;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-yet-to-bat {
            background: #607D8B;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-bowling {
            background: #2196F3;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        .status-bowled {
            background: #9C27B0;
            color: white;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        
        /* ✅ SWPL ট্যাব এনিমেশন - জুম এফেক্ট */
        .tab-switch-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.98);
            z-index: 10000;
            display: flex;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s ease;
        }
        
        .swpl-animation {
            text-align: center;
        }
        
        .swpl-animation h1 {
            font-size: 5rem;
            font-weight: 900;
            letter-spacing: 15px;
            text-transform: uppercase;
            background: linear-gradient(45deg, #ffd700, #ff9800, #ff5722);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: zoomIn 2s ease-out;
            margin-bottom: 30px;
        }
        
        @keyframes zoomIn {
            0% {
                transform: scale(0.3);
                opacity: 0;
            }
            50% {
                transform: scale(1.5);
                opacity: 1;
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }
        
        /* ✅ ট্যাবের নিচে বর্তমান স্কোর ডিসপ্লে */
        .current-score-display {
            background: linear-gradient(90deg, #1a237e 0%, #283593 100%);
            border-radius: 15px;
            padding: 15px 25px;
            margin: 10px 0 20px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 2px solid #ffd700;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            display: none; /* ✅ ডিফল্টভাবে লুকানো */
        }
        
        .current-team-name {
            font-size: 1.8rem;
            font-weight: 700;
            color: white;
        }
        
        .current-score-value {
            font-size: 2.5rem;
            font-weight: 900;
            color: #ffd700;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }
        
        .current-score-details {
            font-size: 1.5rem;
            color: #fff;
            font-weight: 600;
        }
        
        /* বড় এনিমেশন ওভারলে */
        .fullscreen-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 10000;
            display: flex;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        @keyframes fadeOut {
            from { opacity: 1; }
            to { opacity: 0; }
        }
        
        /* সিক্স এনিমেশন */
        .six-animation-overlay {
            background: linear-gradient(135deg, #ffd700 0%, #ff9800 100%);
        }
        
        .six-animation-content {
            text-align: center;
            animation: sixGlowBig 2s ease-in-out;
        }
        
        @keyframes sixGlowBig {
            0% { 
                transform: scale(0.5);
                opacity: 0;
            }
            20% { 
                transform: scale(1.2);
                opacity: 1;
            }
            40% { transform: scale(1); }
            60% { transform: scale(1.1); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }
        
        .six-animation-content h1 {
            font-size: 10rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(255, 215, 0, 0.8),
                0 0 60px rgba(255, 215, 0, 0.6),
                0 0 90px rgba(255, 215, 0, 0.4);
            margin-bottom: 30px;
        }
        
        .six-animation-content h2 {
            font-size: 4rem;
            color: white;
            font-weight: 700;
        }
        
        /* ফোর এনিমেশন */
        .four-animation-overlay {
            background: linear-gradient(135deg, #2196F3 0%, #1976D2 100%);
        }
        
        .four-animation-content {
            text-align: center;
            animation: fourPulseBig 2s ease-in-out;
        }
        
        @keyframes fourPulseBig {
            0% { transform: scale(0.5); opacity: 0; }
            20% { transform: scale(1.2); opacity: 1; }
            40% { transform: scale(0.9); }
            60% { transform: scale(1.1); }
            80% { transform: scale(1); }
            100% { transform: scale(1); }
        }
        
        .four-animation-content h1 {
            font-size: 10rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(33, 150, 243, 0.8),
                0 0 60px rgba(33, 150, 243, 0.6),
                0 0 90px rgba(33, 150, 243, 0.4);
            margin-bottom: 30px;
        }
        
        /* উইকেট এনিমেশন */
        .wicket-animation-overlay {
            background: linear-gradient(135deg, #d32f2f 0%, #f44336 100%);
        }
        
        .wicket-animation-content {
            text-align: center;
            animation: wicketShakeBig 2s ease-in-out;
        }
        
        @keyframes wicketShakeBig {
            0% { transform: translateX(0) scale(0.5); opacity: 0; }
            20% { transform: translateX(0) scale(1.2); opacity: 1; }
            25% { transform: translateX(-30px) rotate(-5deg); }
            35% { transform: translateX(30px) rotate(5deg); }
            45% { transform: translateX(-20px) rotate(-3deg); }
            55% { transform: translateX(20px) rotate(3deg); }
            65% { transform: translateX(-10px) rotate(-2deg); }
            75% { transform: translateX(10px) rotate(2deg); }
            85% { transform: translateX(0) rotate(0); }
            100% { transform: translateX(0) scale(1); }
        }
        
        .wicket-animation-content h1 {
            font-size: 8rem;
            font-weight: 900;
            color: white;
            text-shadow: 
                0 0 30px rgba(244, 67, 54, 0.8),
                0 0 60px rgba(244, 67, 54, 0.6),
                0 0 90px rgba(244, 67, 54, 0.4);
            margin-bottom: 30px;
        }
        
        .wicket-animation-content h2 {
            font-size: 4rem;
            color: white;
            font-weight: 700;
        }
        
        /* ফুটার */
        .footer-section {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0, 0, 0, 0.5);
            padding: 10px 30px;
            text-align: center;
            border-top: 2px solid #283593;
        }
        
        .last-updated {
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* রেসপন্সিভ ডিজাইন */
        @media (max-width: 1200px) {
            .main-score-section {
                grid-template-columns: 1fr;
                height: auto;
            }
            
            .tournament-title {
                font-size: 2.5rem;
            }
            
            .big-score-value {
                font-size: 18rem; /* রেসপন্সিভ */
            }
            
            .big-score-wickets {
                font-size: 6rem;
            }
            
            .big-score-overs {
                font-size: 2.5rem;
            }
            
            .stats-tab-content {
                grid-template-columns: 1fr;
            }
            
            .players-section {
                grid-template-columns: 1fr;
            }
            
            .recent-balls-container {
                grid-template-columns: repeat(6, 1fr);
            }
            
            .swpl-animation h1 {
                font-size: 12rem;
            }
            
            .best-performers-container {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 768px) {
            .tournament-title {
                font-size: 2rem;
            }
            
            .team-names {
                font-size: 1.5rem;
            }
            
            .big-score-value {
                font-size: 12rem; /* রেসপন্সিভ */
            }
            
            .big-score-wickets {
                font-size: 4rem;
            }
            
            .big-score-overs {
                font-size: 2rem;
            }
            
            .target-value {
                font-size: 4rem;
            }
            
            .tab-button {
                font-size: 1rem;
                padding: 12px 10px;
            }
            
            .recent-balls-container {
                grid-template-columns: repeat(3, 1fr);
            }
            
            .stats-grid {
                grid-template-columns: 1fr 1fr;
            }
            
            .player-stats {
                grid-template-columns: 1fr;
            }
            
            .six-animation-content h1,
            .four-animation-content h1,
            .wicket-animation-content h1 {
                font-size: 5rem;
            }
            
            .six-animation-content h2,
            .wicket-animation-content h2 {
                font-size: 2.5rem;
            }
            
            .swpl-animation h1 {
                font-size: 8rem;
            }
        }
        
        @media (max-width: 480px) {
            .tournament-title {
                font-size: 1.5rem;
            }
            
            .big-score-value {
                font-size: 8rem; /* রেসপন্সিভ */
            }
            
            .big-score-wickets {
                font-size: 3rem;
            }
            
            .big-score-overs {
                font-size: 1.5rem;
            }
            
            .target-value {
                font-size: 3rem;
            }
            
            .tab-button {
                font-size: 0.9rem;
                padding: 10px 5px;
            }
            
            .recent-balls-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .player-stats {
                grid-template-columns: 1fr;
            }
            
            .swpl-animation h1 {
                font-size: 5rem;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="scoreboard-container">
        <!-- ট্যাব মেনু -->
        <div class="tab-menu">
            <button class="tab-button active" data-tab="main">🏏 LIVE SCORE</button>
            <button class="tab-button" data-tab="stats">📊 MATCH STATS</button>
            <button class="tab-button" data-tab="batting">🎯 BATTING</button>
            <button class="tab-button" data-tab="bowling">🎾 BOWLING</button>
        </div>
        
        <!-- হেডার সেকশন -->
        <div class="header-section">
            <div class="tournament-title">
                SOCIAL WORK PREMIER LEAGUE - SWPL
            </div>
            <div class="tournament-subtitle">
                LIVE CRICKET SCOREBOARD
            </div>
        </div>
        
        <!-- ম্যাচ ইনফো -->
        <div class="match-info">
            <div class="team-names">
                <span id="team1Display">TEAM A</span>
                <span class="vs-text">VS</span>
                <span id="team2Display">TEAM B</span>
            </div>
            <!-- ✅ ব্যাটিং দলের নাম সঠিকভাবে দেখানো হবে -->
            <div class="batting-team-display" id="battingTeamDisplay">
                Team A Batting
            </div>
            <div class="match-status" id="matchStatusDisplay">MATCH STARTING SOON</div>
        </div>
        
        <!-- ✅ বর্তমান স্কোর ডিসপ্লে (শুধু stats, batting, bowling ট্যাবে দেখা যাবে) -->
        <div class="current-score-display" id="currentScoreDisplay">
            <div class="current-team-name" id="currentBattingTeamName">Team A</div>
            <div class="current-score-value" id="currentScoreValue">0/0</div>
            <div class="current-score-details" id="currentScoreDetails">(0.0 ov)</div>
        </div>
        
        <!-- মেইন ট্যাব কন্টেন্ট -->
        <div class="tab-content active" id="main-tab">
            <div class="main-score-section">
                <!-- লেফট প্যানেল -->
                <div class="left-panel">
                    <!-- ✅ বিশাল রান ডিসপ্লে -->
                    <div class="big-score-display" id="bigScoreDisplay">
                        <div class="innings-badge" id="inningsBadge">1st INNINGS</div>
                        <div class="wickets-badge" id="wicketsBadge">0 WICKETS</div>
                        
                        <div class="big-score-title">TOTAL SCORE</div>
                        
                        <!-- ✅ বিশাল রান এবং উইকেট -->
                        <div class="score-container">
                            <div class="big-score-value" id="totalRunsDisplay">0</div>
                            <div class="big-score-wickets" id="totalWicketsDisplay">/0</div>
                        </div>
                        
                        <div class="big-score-overs" id="totalOversDisplay">0.0 overs</div>
                        <div class="big-score-runrate" id="runRateDisplay">Run Rate: 0.00</div>
                    </div>
                    
                    <!-- ✅ টার্গেট ডিসপ্লে -->
                    <div class="target-display-box" id="targetDisplayBox" style="display: none;">
                        <div class="target-title">TARGET TO WIN</div>
                        <div class="target-value" id="targetDisplay">-</div>
                        
                        <div class="target-info" id="targetInfoDisplay">1st innings in progress</div>
                        
                        <div class="target-details" id="targetDetailsDisplay">
                        </div>
                    </div>
                    
                    <!-- ✅ ম্যাচ রেজাল্ট -->
                    <div class="match-result-display" id="matchResultBox" style="display: none;">
                        <div class="result-title" id="resultTitle">MATCH RESULT</div>
                        <div class="result-winner" id="resultWinnerDisplay">-</div>
                        <div class="result-margin" id="resultMarginDisplay">-</div>
                    </div>
                    
                    <!-- ✅ প্লেয়ার সেকশন -->
                    <div class="players-section">
                        <!-- ব্যাটসম্যান ১ -->
                        <div class="player-box">
                            <div class="player-header">
                                <div class="player-title">BATSMAN</div> <!-- শুধু লেবেল লুকানো -->
                            </div>
                            <!-- ✅ নামের ডানদিতে strike লেখা -->
                            <div class="player-name-container">
                                <div class="player-name" id="batsman1NameDisplay">PLAYER 1</div>
                                <div class="strike-badge" id="strike1Badge" style="display: none;">STRIKE</div>
                            </div>
                            <div class="player-stats">
                                <div class="stat-item">
                                    <div class="stat-label">RUNS</div>
                                    <div class="stat-value" id="batsman1RunsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">BALLS</div>
                                    <div class="stat-value" id="batsman1BallsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">S/R</div>
                                    <div class="stat-value" id="batsman1SRDisplay">0.00</div>
                                </div>
                            </div>
                        </div>
                        
                        <!-- ব্যাটসম্যান ২ -->
                        <div class="player-box">
                            <div class="player-header">
                                <div class="player-title">BATSMAN</div> <!-- শুধু লেবেল লুকানো -->
                            </div>
                            <!-- ✅ নামের ডানদিতে strike লেখা -->
                            <div class="player-name-container">
                                <div class="player-name" id="batsman2NameDisplay">PLAYER 2</div>
                                <div class="strike-badge" id="strike2Badge" style="display: none;">STRIKE</div>
                            </div>
                            <div class="player-stats">
                                <div class="stat-item">
                                    <div class="stat-label">RUNS</div>
                                    <div class="stat-value" id="batsman2RunsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">BALLS</div>
                                    <div class="stat-value" id="batsman2BallsDisplay">0</div>
                                </div>
                                <div class="stat-item">
                                    <div class="stat-label">S/R</div>
                                    <div class="stat-value" id="batsman2SRDisplay">0.00</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- রাইট প্যানেল -->
                <div class="right-panel">
                    <!-- বোলার সেকশন -->
                    <div class="bowler-section">
                        <div class="bowler-title">CURRENT BOWLER</div>
                        <div class="bowler-name" id="bowlerNameDisplay">BOWLER 1</div>
                        <div class="bowler-info">
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">OVERS</div>
                                <div class="bowler-stat-value" id="bowlerOversDisplay">0.0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">RUNS</div>
                                <div class="bowler-stat-value" id="bowlerRunsDisplay">0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">WICKETS</div>
                                <div class="bowler-stat-value" id="bowlerWicketsDisplay">0</div>
                            </div>
                            <div class="bowler-stat">
                                <div class="bowler-stat-label">ECON</div>
                                <div class="bowler-stat-value" id="bowlerEconDisplay">0.00</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- শেষ ৬ বলের ডিসপ্লে -->
                    <div class="recent-balls-section">
                        <div class="recent-balls-title">LAST 6 BALLS</div>
                        <div class="recent-balls-container" id="recentBallsContainer">
                            <!-- বলগুলো ডায়নামিকভাবে লোড হবে -->
                            <div class="ball-item">
                                <div class="ball-number">1</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">2</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">3</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">4</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">5</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                            <div class="ball-item">
                                <div class="ball-number">6</div>
                                <div class="ball-value">-</div>
                                <div class="ball-type">-</div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- রিসেন্ট অ্যাকটিভিটি -->
                    <div class="recent-activity">
                        <div class="activity-title">RECENT ACTIVITY</div>
                        <div class="activity-list" id="activityList">
                            <div class="activity-item">
                                <span class="activity-runs">Match Started</span>
                                <span class="activity-player">Ready</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- স্ট্যাটিস্টিক্স ট্যাব -->
        <div class="tab-content" id="stats-tab">
            <div class="stats-tab-content">
                <div class="stats-section">
                    <h2 class="stats-title">BEST PERFORMERS - 1ST INNINGS</h2>
                    
                    <!-- ✅ Best 3 Batsmen & Bowlers টেবিল -->
                    <div class="best-performers-container">
                        <!-- Best 3 Batsmen টেবিল -->
                        <div class="best-batsmen-table">
                            <div class="table-header" id="batsmenTableHeader1">TEAM A - TOP 3 BATSMEN</div>
                            <div class="performers-list" id="topBatsmenList1">
                                <!-- ডায়নামিকভাবে লোড হবে -->
                                <div class="performer-item">
                                    <span class="performer-name">No data</span>
                                    <span class="performer-stats">0 (0)</span>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Best 3 Bowlers টেবিল -->
                        <div class="best-bowlers-table">
                            <div class="table-header" id="bowlersTableHeader1">TEAM B - TOP 3 BOWLERS</div>
                            <div class="performers-list" id="topBowlersList1">
                                <!-- ডায়নামিকভাবে লোড হবে -->
                                <div class="performer-item">
                                    <span class="performer-name">No data</span>
                                    <span class="performer-stats">0/0</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- ✅ 2nd Innings Best Performers (যখন দ্বিতীয় ইনিংস আসবে) -->
                    <div class="second-innings-performers" id="secondInningsPerformers" style="display: none;">
                        <h2 class="stats-title">BEST PERFORMERS - 2ND INNINGS</h2>
                        <div class="best-performers-container">
                            <!-- Best 3 Batsmen 2nd Innings টেবিল -->
                            <div class="best-batsmen-table">
                                <div class="table-header" id="batsmenTableHeader2">TEAM B - TOP 3 BATSMEN</div>
                                <div class="performers-list" id="topBatsmenList2">
                                    <!-- ডায়নামিকভাবে লোড হবে -->
                                    <div class="performer-item">
                                        <span class="performer-name">No data</span>
                                        <span class="performer-stats">0 (0)</span>
                                    </div>
                                </div>
                            </div>
                            
                            <!-- Best 3 Bowlers 2nd Innings টেবিল -->
                            <div class="best-bowlers-table">
                                <div class="table-header" id="bowlersTableHeader2">TEAM A - TOP 3 BOWLERS</div>
                                <div class="performers-list" id="topBowlersList2">
                                    <!-- ডায়নামিকভাবে লোড হবে -->
                                    <div class="performer-item">
                                        <span class="performer-name">No data</span>
                                        <span class="performer-stats">0/0</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Match Overview Stats -->
                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-card-title">TOTAL RUNS</div>
                            <div class="stat-card-value" id="statsTotalRuns">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">TOTAL WICKETS</div>
                            <div class="stat-card-value" id="statsTotalWickets">0</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">RUN RATE</div>
                            <div class="stat-card-value" id="statsRunRate">0.00</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-card-title">REQUIRED RR</div>
                            <div class="stat-card-value" id="statsRequiredRR">0.00</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- ব্যাটিং পারফরম্যান্স ট্যাব -->
        <div class="tab-content" id="batting-tab">
            <div class="stats-section">
                <h2 class="stats-title">BATTING PERFORMANCE</h2>
                
                <!-- ✅ সমস্ত ব্যাটসম্যানের তালিকা (কারেন্ট ব্যাটসম্যান সেকশন সরানো হয়েছে) -->
                <div class="all-batsmen-section">
                    <h3 class="subsection-title">ALL BATSMEN</h3>
                    <div class="batsmen-table-container">
                        <table class="batsmen-table">
                            <thead>
                                <tr>
                                    <th>Batsman</th>
                                    <th>Runs</th>
                                    <th>Balls</th>
                                    <th>4s</th>
                                    <th>6s</th>
                                    <th>S/R</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody id="allBatsmenTable">
                                <!-- ডাইনামিকভাবে লোড হবে -->
                                <tr>
                                    <td>PLAYER 1</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0.00</td>
                                    <td><span class="status-batting">Batting</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- ✅ বোলিং পারফরম্যান্স ট্যাব - আপডেটেড -->
        <div class="tab-content" id="bowling-tab">
            <div class="stats-section">
                <h2 class="stats-title">BOWLING PERFORMANCE</h2>
                
                <!-- ✅ সমস্ত বোলারের তালিকা (কারেন্ট বোলার সেকশন সরানো হয়েছে) -->
                <div class="all-bowlers-section">
                    <h3 class="subsection-title">ALL BOWLERS</h3>
                    <div class="bowlers-table-container">
                        <table class="bowlers-table">
                            <thead>
                                <tr>
                                    <th>Bowler</th>
                                    <th>Overs</th>
                                    <th>Runs</th>
                                    <th>Wickets</th>
                                    <th>Maidens</th>
                                    <th>Econ</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody id="allBowlersTable">
                                <!-- ডাইনামিকভাবে লোড হবে -->
                                <tr>
                                    <td>BOWLER 1</td>
                                    <td>0.0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0</td>
                                    <td>0.00</td>
                                    <td><span class="status-bowling">Bowling</span></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- ফুটার -->
        <div class="footer-section">
            <div class="last-updated" id="lastUpdatedDisplay">
                Last Updated: <span id="lastUpdatedTime">00:00:00</span>
            </div>
        </div>
    </div>

    <script>
        // ট্যাব সিস্টেম
        let currentTab = 'main';
        let tabSwitchInProgress = false;
        
        function setupTabs() {
            const tabButtons = document.querySelectorAll('.tab-button');
            const tabContents = document.querySelectorAll('.tab-content');
            const currentScoreDisplay = document.getElementById('currentScoreDisplay');
            
            // ✅ প্রথমে currentScoreDisplay লুকানো রাখা হয়েছে
            currentScoreDisplay.style.display = 'none';
            
            tabButtons.forEach(button => {
                button.addEventListener('click', () => {
                    if (tabSwitchInProgress) return;
                    
                    const tabId = button.getAttribute('data-tab');
                    if (tabId === currentTab) return;
                    
                    // ট্যাব এনিমেশন শো
                    showTabSwitchAnimation();
                    
                    // ট্যাব স্যুইচ ফ্লাগ সেট
                    tabSwitchInProgress = true;
                    
                    // ২ সেকেন্ড পর ট্যাব ওপেন
                    setTimeout(() => {
                        // সব ট্যাব থেকে active ক্লাস রিমুভ
                        tabButtons.forEach(btn => btn.classList.remove('active'));
                        tabContents.forEach(content => content.classList.remove('active'));
                        
                        // নির্বাচিত ট্যাব একটিভেট
                        button.classList.add('active');
                        document.getElementById(`${tabId}-tab`).classList.add('active');
                        
                        // ✅ বর্তমান স্কোর ডিসপ্লে শো/হাইড
                        if (tabId === 'main') {
                            // Live Score ট্যাবে লুকানো
                            currentScoreDisplay.style.display = 'none';
                        } else {
                            // Stats, Batting, Bowling ট্যাবে দেখানো
                            currentScoreDisplay.style.display = 'flex';
                        }
                        
                        // বর্তমান ট্যাব আপডেট
                        currentTab = tabId;
                        
                        // ট্যাব স্যুইচ ফ্লাগ রিসেট
                        tabSwitchInProgress = false;
                    }, 2000);
                });
            });
        }
        
        // ✅ SWPL ট্যাব স্যুইচ এনিমেশন - জুম এফেক্ট
        function showTabSwitchAnimation() {
            // এনিমেশন ওভারলে তৈরি
            const overlay = document.createElement('div');
            overlay.className = 'tab-switch-animation';
            
            overlay.innerHTML = `
                <div class="swpl-animation">
                    <h1>SWPL</h1>
                </div>
            `;
            
            document.body.appendChild(overlay);
            
            // ২ সেকেন্ড পর এনিমেশন সরানো
            setTimeout(() => {
                overlay.style.animation = 'fadeOut 0.5s ease';
                setTimeout(() => {
                    if (overlay.parentNode) {
                        overlay.parentNode.removeChild(overlay);
                    }
                }, 500);
            }, 2000);
        }
        
        // ✅ বর্তমান স্কোর ডিসপ্লে আপডেট - ট্যাবের উপর নির্ভর করে
        function updateCurrentScoreDisplay(matchData) {
            const currentScoreDisplay = document.getElementById('currentScoreDisplay');
            
            if (matchData.battingTeam && matchData.totalRuns !== undefined) {
                // ডাটা আপডেট করো
                document.getElementById('currentBattingTeamName').textContent = matchData.battingTeam;
                document.getElementById('currentScoreValue').textContent = 
                    `${matchData.totalRuns || 0}/${matchData.totalWickets || 0}`;
                
                // ওভার ক্যালকুলেশন
                const totalBalls = matchData.totalBalls || 0;
                const overs = calculateOvers(totalBalls);
                document.getElementById('currentScoreDetails').textContent = `(${overs} ov)`;
                
                // ✅ শুধু Stats, Batting, Bowling ট্যাবে দেখাও
                if (currentTab !== 'main') {
                    currentScoreDisplay.style.display = 'flex';
                }
            }
        }
        
        // ✅ Best Performers আপডেট
        function updateBestPerformers(matchData) {
            const batsmenList = matchData.batsmenList || [];
            const bowlersList = matchData.bowlersList || [];
            const team1 = matchData.team1 || "TEAM A";
            const team2 = matchData.team2 || "TEAM B";
            
            // Top 3 Batsmen (দলের উপর ভিত্তি করে)
            const topBatsmen = [...batsmenList]
                .filter(b => b.runs > 0)
                .sort((a, b) => b.runs - a.runs)
                .slice(0, 3);
            
            // Top 3 Bowlers (বিপক্ষ দলের)
            const topBowlers = [...bowlersList]
                .filter(b => b.wickets > 0 || b.balls > 0)
                .sort((a, b) => {
                    // প্রথমে উইকেট, তারপর কম রান
                    if (b.wickets !== a.wickets) return b.wickets - a.wickets;
                    return a.runs - b.runs;
                })
                .slice(0, 3);
            
            // Update 1st Innings Tables
            if (matchData.innings === 1) {
                // Batting team is team1 in 1st innings
                document.getElementById('batsmenTableHeader1').textContent = `${team1} - TOP 3 BATSMEN`;
                document.getElementById('bowlersTableHeader1').textContent = `${team2} - TOP 3 BOWLERS`;
                
                updatePerformersList('topBatsmenList1', topBatsmen, true);
                updatePerformersList('topBowlersList1', topBowlers, false);
                
                // Hide 2nd innings section
                document.getElementById('secondInningsPerformers').style.display = 'none';
            } 
            // Show 2nd Innings Tables when 2nd innings starts
            else if (matchData.innings === 2) {
                // Show 2nd innings section
                document.getElementById('secondInningsPerformers').style.display = 'block';
                
                // Update 1st innings tables
                const firstInningsBatsmen = matchData.firstInningsBatsmen || topBatsmen;
                const firstInningsBowlers = matchData.firstInningsBowlers || topBowlers;
                
                document.getElementById('batsmenTableHeader1').textContent = `${matchData.firstInningsBattingTeam || team1} - TOP 3 BATSMEN`;
                document.getElementById('bowlersTableHeader1').textContent = `${matchData.firstInningsBowlingTeam || team2} - TOP 3 BOWLERS`;
                
                updatePerformersList('topBatsmenList1', firstInningsBatsmen, true);
                updatePerformersList('topBowlersList1', firstInningsBowlers, false);
                
                // Update 2nd innings tables
                // Batting team is team2 in 2nd innings
                document.getElementById('batsmenTableHeader2').textContent = `${team2} - TOP 3 BATSMEN`;
                document.getElementById('bowlersTableHeader2').textContent = `${team1} - TOP 3 BOWLERS`;
                
                updatePerformersList('topBatsmenList2', topBatsmen, true);
                updatePerformersList('topBowlersList2', topBowlers, false);
            }
        }
        
        function updatePerformersList(listId, performers, isBatsman) {
            const listContainer = document.getElementById(listId);
            listContainer.innerHTML = '';
            
            if (performers.length === 0) {
                for (let i = 0; i < 3; i++) {
                    const item = document.createElement('div');
                    item.className = 'performer-item';
                    item.innerHTML = `
                        <span class="performer-name">No data</span>
                        <span class="performer-stats">-</span>
                    `;
                    listContainer.appendChild(item);
                }
                return;
            }
            
            performers.forEach(performer => {
                const item = document.createElement('div');
                item.className = 'performer-item';
                
                if (isBatsman) {
                    item.innerHTML = `
                        <span class="performer-name">${performer.name}</span>
                        <span class="performer-stats">${performer.runs || 0} (${performer.balls || 0})</span>
                    `;
                } else {
                    const overs = calculateOvers(performer.balls || 0);
                    item.innerHTML = `
                        <span class="performer-name">${performer.name}</span>
                        <span class="performer-stats">${performer.wickets || 0}/${performer.runs || 0}</span>
                    `;
                }
                
                listContainer.appendChild(item);
            });
            
            // Fill remaining slots if less than 3 performers
            for (let i = performers.length; i < 3; i++) {
                const item = document.createElement('div');
                item.className = 'performer-item';
                item.innerHTML = `
                    <span class="performer-name">-</span>
                    <span class="performer-stats">-</span>
                `;
                listContainer.appendChild(item);
            }
        }
        
        // বড় এনিমেশন শো করার ফাংশন
        function showFullscreenAnimation(type, batsmanName = null, bowlerName = null) {
            // কোনো এক্টিভ এনিমেশন থাকলে বন্ধ করো
            hideFullscreenAnimation();
            
            const overlay = document.createElement('div');
            overlay.className = 'fullscreen-animation';
            
            let content = '';
            
            if (type === 'six') {
                overlay.classList.add('six-animation-overlay');
                content = `
                    <div class="six-animation-content">
                        <h1>🎉 SIX! 🎉</h1>
                        <h2>${batsmanName || 'Batsman'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">What a massive hit!</h3>
                    </div>
                `;
            } else if (type === 'four') {
                overlay.classList.add('four-animation-overlay');
                content = `
                    <div class="four-animation-content">
                        <h1>🔥 FOUR! 🔥</h1>
                        <h2>${batsmanName || 'Batsman'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">Beautiful shot!</h3>
                    </div>
                `;
            } else if (type === 'wicket') {
                overlay.classList.add('wicket-animation-overlay');
                content = `
                    <div class="wicket-animation-content">
                        <h1>🏏 WICKET! 🏏</h1>
                        <h2>${batsmanName || 'Batsman'} ✕ ${bowlerName || 'Bowler'}</h2>
                        <h3 style="font-size: 3rem; color: white; margin-top: 20px;">OUT!</h3>
                    </div>
                `;
            }
            
            overlay.innerHTML = content;
            document.body.appendChild(overlay);
            
            // 3 সেকেন্ড পর এনিমেশন সরানো
            setTimeout(() => {
                hideFullscreenAnimation();
            }, 3000);
        }
        
        // এনিমেশন সরানোর ফাংশন
        function hideFullscreenAnimation() {
            const existingAnimation = document.querySelector('.fullscreen-animation');
            if (existingAnimation) {
                existingAnimation.style.animation = 'fadeOut 0.5s ease';
                setTimeout(() => {
                    if (existingAnimation.parentNode) {
                        existingAnimation.parentNode.removeChild(existingAnimation);
                    }
                }, 500);
            }
        }
        
        // ট্যাব কন্টেন্ট আপডেট করার ফাংশন
        function updateTabContent(matchData) {
            // বর্তমান স্কোর ডিসপ্লে আপডেট
            updateCurrentScoreDisplay(matchData);
            
            // Best Performers আপডেট
            updateBestPerformers(matchData);
            
            // ব্যাটিং ট্যাব আপডেট
            updateBattingTab(matchData);
            
            // বোলিং ট্যাব আপডেট
            updateBowlingTab(matchData);
        }
        
        // ব্যাটিং ট্যাব আপডেট
        function updateBattingTab(matchData) {
            // ✅ সমস্ত ব্যাটসম্যানের টেবিল আপডেট
            const batsmenList = matchData.batsmenList || [];
            const batsman1 = matchData.batsman1 || {};
            const batsman2 = matchData.batsman2 || {};
            
            const tableBody = document.getElementById('allBatsmenTable');
            tableBody.innerHTML = '';
            
            batsmenList.forEach(batsman => {
                const row = document.createElement('tr');
                
                // বর্তমান ব্যাটসম্যান চেক
                const isBatting = batsman.name === batsman1.name || batsman.name === batsman2.name;
                const isOut = batsman.isOut;
                
                let status = '';
                if (isBatting && !isOut) {
                    status = '<span class="status-batting">Batting</span>';
                } else if (isOut) {
                    status = '<span class="status-out">Out</span>';
                } else if (batsman.balls > 0) {
                    status = '<span class="status-out">Out</span>';
                } else {
                    status = '<span class="status-yet-to-bat">Yet to Bat</span>';
                }
                
                row.innerHTML = `
                    <td>${batsman.name}</td>
                    <td>${batsman.runs || 0}</td>
                    <td>${batsman.balls || 0}</td>
                    <td>${batsman.fours || 0}</td>
                    <td>${batsman.sixes || 0}</td>
                    <td>${batsman.strikerate ? batsman.strikerate.toFixed(2) : '0.00'}</td>
                    <td>${status}</td>
                `;
                
                tableBody.appendChild(row);
            });
        }
        
        // ✅ বোলিং ট্যাব আপডেট - সব বোলার দেখানো
        function updateBowlingTab(matchData) {
            // ✅ সমস্ত বোলারের টেবিল আপডেট
            const bowlersList = matchData.bowlersList || [];
            const bowler = matchData.bowler || {};
            const currentBowlerName = bowler.name || '';
            
            const tableBody = document.getElementById('allBowlersTable');
            tableBody.innerHTML = '';
            
            bowlersList.forEach(bowler => {
                const row = document.createElement('tr');
                
                const isBowling = bowler.name === currentBowlerName;
                const status = isBowling ? 
                    '<span class="status-bowling">Bowling</span>' : 
                    (bowler.balls > 0 ? '<span class="status-bowled">Bowled</span>' : '<span class="status-yet-to-bat">Yet to Bowl</span>');
                
                // বোলার স্ট্যাটিস্টিক্স
                const overs = calculateOvers(bowler.balls || 0);
                const economy = bowler.balls > 0 ? ((bowler.runs || 0) / parseFloat(overs)).toFixed(2) : '0.00';
                
                row.innerHTML = `
                    <td>${bowler.name}</td>
                    <td>${overs}</td>
                    <td>${bowler.runs || 0}</td>
                    <td>${bowler.wickets || 0}</td>
                    <td>${bowler.maidens || 0}</td>
                    <td>${economy}</td>
                    <td>${status}</td>
                `;
                
                tableBody.appendChild(row);
            });
        }
        
        // ওভার ক্যালকুলেশন ফাংশন
        function calculateOvers(balls) {
            const fullOvers = Math.floor(balls / 6);
            const remainingBalls = balls % 6;
            return parseFloat(fullOvers + (remainingBalls / 10)).toFixed(1);
        }
        
        // ✅ Firebase থেকে ডাটা লোড এবং ডিসপ্লে আপডেট
        function updateDisplay() {
            try {
                database.ref('matchData').on('value', (snapshot) => {
                    if (snapshot.exists()) {
                        const matchData = snapshot.val();
                        const previousData = window.previousMatchData || {};
                        
                        // টিম নাম
                        document.getElementById('team1Display').textContent = matchData.team1 || "TEAM A";
                        document.getElementById('team2Display').textContent = matchData.team2 || "TEAM B";
                        
                        // ✅ ব্যাটিং দল ডিসপ্লে - সঠিক দলের নাম
                        const battingTeamName = matchData.battingTeam || "TEAM A";
                        document.getElementById('battingTeamDisplay').textContent = `${battingTeamName} Batting`;
                        
                        // ম্যাচ স্ট্যাটাস
                        document.getElementById('matchStatusDisplay').textContent = matchData.matchStatus || "MATCH STARTING SOON";
                        
                        // ✅ বিশাল রান ডিসপ্লে এনিমেশন
                        const bigScoreDisplay = document.getElementById('bigScoreDisplay');
                        const runsElement = document.getElementById('totalRunsDisplay');
                        const wicketsElement = document.getElementById('totalWicketsDisplay');
                        const oldRuns = parseInt(runsElement.textContent) || 0;
                        const newRuns = matchData.totalRuns || 0;
                        
                        // ✅ উইকেট স্ল্যাশ (/) সহ ডানদিকে
                        wicketsElement.textContent = `/${matchData.totalWickets || 0}`;
                        
                        // বিশেষ এনিমেশন চেক
                        if (matchData.specialEvents?.currentAnimation) {
                            const animation = matchData.specialEvents.currentAnimation;
                            const previousAnimation = previousData.specialEvents?.currentAnimation;
                            
                            if (animation && animation !== previousAnimation) {
                                // ৪, ৬, বা উইকেট এর জন্য বড় এনিমেশন শো
                                if (animation === 'six') {
                                    const batsman = matchData.specialEvents?.lastSix?.batsman;
                                    showFullscreenAnimation('six', batsman);
                                } else if (animation === 'four') {
                                    const batsman = matchData.specialEvents?.lastFour?.batsman;
                                    showFullscreenAnimation('four', batsman);
                                } else if (animation === 'wicket') {
                                    const batsman = matchData.specialEvents?.lastWicket?.batsman;
                                    const bowler = matchData.specialEvents?.lastWicket?.bowler;
                                    showFullscreenAnimation('wicket', batsman, bowler);
                                }
                            }
                            
                            bigScoreDisplay.classList.remove('six-animation', 'wicket-animation', 'four-animation');
                            
                            if (animation === 'six') {
                                bigScoreDisplay.classList.add('six-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('six-animation');
                                }, 1000);
                            } else if (animation === 'wicket') {
                                bigScoreDisplay.classList.add('wicket-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('wicket-animation');
                                }, 1000);
                            } else if (animation === 'four') {
                                bigScoreDisplay.classList.add('four-animation');
                                setTimeout(() => {
                                    bigScoreDisplay.classList.remove('four-animation');
                                }, 1000);
                            }
                        }
                        
                        if (oldRuns !== newRuns) {
                            runsElement.style.animation = 'none';
                            setTimeout(() => {
                                runsElement.style.animation = 'scorePulse 0.5s ease-out';
                            }, 10);
                        }
                        runsElement.textContent = newRuns;
                        
                        // উইকেটস
                        document.getElementById('wicketsBadge').textContent = `${matchData.totalWickets || 0} WICKET${matchData.totalWickets !== 1 ? 'S' : ''}`;
                        
                        // ইনিংস ব্যাজ
                        document.getElementById('inningsBadge').textContent = (matchData.innings === 1) ? "1st INNINGS" : "2nd INNINGS";
                        
                        // মোট বল থেকে ওভার ক্যালকুলেশন
                        const totalBalls = matchData.totalBalls || 0;
                        const totalOvers = calculateOvers(totalBalls);
                        document.getElementById('totalOversDisplay').textContent = `${totalOvers} overs`;
                        
                        // ✅ রান রেট ছোট করা হয়েছে
                        const totalOversDecimal = totalBalls / 6;
                        const runRate = totalOversDecimal > 0 ? ((matchData.totalRuns || 0) / totalOversDecimal).toFixed(2) : "0.00";
                        document.getElementById('runRateDisplay').textContent = `RR: ${runRate}`;
                        
                        // ✅ টার্গেট ডিসপ্লে
                        const targetBox = document.getElementById('targetDisplayBox');
                        const resultBox = document.getElementById('matchResultBox');
                        const targetDetails = document.getElementById('targetDetailsDisplay');
                        
                        if (matchData.matchStatus === "MATCH ENDED" && matchData.matchResult) {
                            // ম্যাচ রেজাল্ট দেখানো
                            targetBox.style.display = 'none';
                            resultBox.style.display = 'block';
                            
                            document.getElementById('resultWinnerDisplay').textContent = matchData.matchResult.winner || "-";
                            document.getElementById('resultMarginDisplay').textContent = 
                                `Won by ${matchData.matchResult.winBy || "-"}`;
                        } else if (matchData.innings === 2 && matchData.target) {
                            // ২য় ইনিংস টার্গেট দেখানো
                            targetBox.style.display = 'block';
                            resultBox.style.display = 'none';
                            
                            document.getElementById('targetDisplay').textContent = matchData.target;
                            
                            const ballsRemaining = ((matchData.totalOvers || 20) * 6) - totalBalls;
                            const runsNeeded = matchData.target - (matchData.totalRuns || 0);
                            const oversRemaining = (ballsRemaining / 6).toFixed(1);
                            
                            if (runsNeeded > 0) {
                                document.getElementById('targetInfoDisplay').textContent = 
                                    `Chasing ${matchData.target} runs`;
                                
                                targetDetails.innerHTML = `
                                    <div style="font-size: 2.8rem; margin-bottom: 5px;">
                                        <span style="color: #ffeb3b;">NEED</span> 
                                        <span style="color: #fff; text-shadow: 2px 2px 4px rgba(0,0,0,0.7);">${runsNeeded}</span> 
                                        <span style="color: #ffeb3b;">RUNS</span>
                                    </div>
                                    <div style="font-size: 2.2rem;">
                                        <span style="color: #81c784;">IN</span> 
                                        <span style="color: #fff; text-shadow: 2px 2px 4px rgba(0,0,0,0.7);">${ballsRemaining}</span> 
                                        <span style="color: #81c784;">BALLS</span>
                                        <span style="color: #bbdefb;">(${oversRemaining} overs)</span>
                                    </div>
                                `;
                            } else {
                                document.getElementById('targetInfoDisplay').textContent = `TARGET ACHIEVED!`;
                                
                                targetDetails.innerHTML = `
                                    <div style="font-size: 3rem; color: #ffd700; text-shadow: 2px 2px 8px rgba(255, 215, 0, 0.7);">
                                        🏆 MATCH WON! 🏆
                                    </div>
                                    <div style="font-size: 2.2rem; margin-top: 10px; color: #fff;">
                                        ${matchData.totalRuns || 0}/${matchData.totalWickets || 0}
                                    </div>
                                `;
                            }
                        } else {
                            targetBox.style.display = 'none';
                            resultBox.style.display = 'none';
                        }
                        
                        // ✅ ব্যাটসম্যান ১ - শুধু নাম দেখানো
                        document.getElementById('batsman1NameDisplay').textContent = matchData.batsman1?.name || "PLAYER 1";
                        document.getElementById('batsman1RunsDisplay').textContent = matchData.batsman1?.runs || 0;
                        document.getElementById('batsman1BallsDisplay').textContent = matchData.batsman1?.balls || 0;
                        document.getElementById('batsman1SRDisplay').textContent = (matchData.batsman1?.strikerate || 0).toFixed(2);
                        
                        // ✅ ব্যাটসম্যান ২ - শুধু নাম দেখানো
                        document.getElementById('batsman2NameDisplay').textContent = matchData.batsman2?.name || "PLAYER 2";
                        document.getElementById('batsman2RunsDisplay').textContent = matchData.batsman2?.runs || 0;
                        document.getElementById('batsman2BallsDisplay').textContent = matchData.batsman2?.balls || 0;
                        document.getElementById('batsman2SRDisplay').textContent = (matchData.batsman2?.strikerate || 0).toFixed(2);
                        
                        // ✅ স্ট্রাইক ইন্ডিকেটর আপডেট - নামের ডানদিকে
                        if (matchData.batsman1?.isStriker) {
                            document.getElementById('strike1Badge').style.display = 'block';
                            document.getElementById('strike2Badge').style.display = 'none';
                        } else {
                            document.getElementById('strike1Badge').style.display = 'none';
                            document.getElementById('strike2Badge').style.display = 'block';
                        }
                        
                        // বোলার
                        document.getElementById('bowlerNameDisplay').textContent = matchData.bowler?.name || "BOWLER 1";
                        document.getElementById('bowlerOversDisplay').textContent = matchData.bowler?.overs || "0.0";
                        document.getElementById('bowlerRunsDisplay').textContent = matchData.bowler?.runs || 0;
                        document.getElementById('bowlerWicketsDisplay').textContent = matchData.bowler?.wickets || 0;
                        document.getElementById('bowlerEconDisplay').textContent = (matchData.bowler?.economy || 0).toFixed(2);
                        
                        // ✅ শেষ ৬ বলের ডিসপ্লে আপডেট
                        updateRecentBalls(matchData.recentBalls || []);
                        
                        // রিসেন্ট অ্যাকটিভিটি
                        updateActivityList(matchData.runLog || []);
                        
                        // লাস্ট আপডেটেড
                        document.getElementById('lastUpdatedTime').textContent = matchData.lastUpdated || new Date().toLocaleTimeString();
                        
                        // স্ট্যাটিস্টিক্স আপডেট
                        updateStatistics(matchData);
                        
                        // ট্যাব কন্টেন্ট আপডেট
                        updateTabContent(matchData);
                        
                        // প্রিভিয়াস ডাটা সেভ
                        window.previousMatchData = matchData;
                        
                        document.getElementById('matchStatusDisplay').style.background = '#4CAF50';
                    }
                }, (error) => {
                    console.error("Error loading from Firebase:", error);
                    document.getElementById('matchStatusDisplay').style.background = '#f44336';
                    document.getElementById('matchStatusDisplay').textContent = "DISCONNECTED";
                });
            } catch (e) {
                console.log("Error in updateDisplay:", e);
            }
        }
        
        // স্ট্যাটিস্টিক্স আপডেট
        function updateStatistics(matchData) {
            // ম্যাচ ওভারভিউ স্ট্যাটস
            document.getElementById('statsTotalRuns').textContent = matchData.totalRuns || 0;
            document.getElementById('statsTotalWickets').textContent = matchData.totalWickets || 0;
            
            // রান রেট
            const totalBalls = matchData.totalBalls || 0;
            const totalOversDecimal = totalBalls / 6;
            const runRate = totalOversDecimal > 0 ? ((matchData.totalRuns || 0) / totalOversDecimal).toFixed(2) : "0.00";
            document.getElementById('statsRunRate').textContent = runRate;
            
            // রিকোয়ার্ড রান রেট
            if (matchData.innings === 2 && matchData.target) {
                const ballsRemaining = ((matchData.totalOvers || 20) * 6) - totalBalls;
                const runsNeeded = matchData.target - (matchData.totalRuns || 0);
                const requiredRR = ballsRemaining > 0 ? ((runsNeeded / ballsRemaining) * 6).toFixed(2) : "0.00";
                document.getElementById('statsRequiredRR').textContent = requiredRR;
            } else {
                document.getElementById('statsRequiredRR').textContent = "0.00";
            }
        }
        
        // ✅ শেষ ৬ বলের ডিসপ্লে আপডেট
        function updateRecentBalls(recentBalls) {
            const container = document.getElementById('recentBallsContainer');
            container.innerHTML = '';
            
            const ballsToShow = [...recentBalls].reverse().slice(0, 6);
            
            if (ballsToShow.length === 0) {
                for (let i = 1; i <= 6; i++) {
                    const ballItem = document.createElement('div');
                    ballItem.className = 'ball-item';
                    ballItem.innerHTML = `
                        <div class="ball-number">${i}</div>
                        <div class="ball-value">-</div>
                        <div class="ball-type">-</div>
                    `;
                    container.appendChild(ballItem);
                }
                return;
            }
            
            ballsToShow.forEach((ball, index) => {
                const ballItem = document.createElement('div');
                ballItem.className = 'ball-item';
                
                if (ball === 'W') {
                    ballItem.classList.add('wicket');
                } else if (ball === '4') {
                    ballItem.classList.add('four');
                } else if (ball === '6') {
                    ballItem.classList.add('six');
                } else if (ball.startsWith('WD')) {
                    ballItem.classList.add('wide');
                } else if (ball.startsWith('NB')) {
                    ballItem.classList.add('noball');
                }
                
                if (index === 0) {
                    ballItem.classList.add('latest');
                }
                
                let ballValue = ball;
                let ballType = "run";
                
                if (ball === 'W') {
                    ballValue = 'W';
                    ballType = 'wicket';
                } else if (ball === '0') {
                    ballValue = '0';
                    ballType = 'dot';
                } else if (ball.startsWith('WD')) {
                    ballValue = ball.replace('WD+', '');
                    ballType = 'wide';
                } else if (ball.startsWith('NB')) {
                    ballValue = ball.replace('NB+', '');
                    ballType = 'noball';
                } else {
                    ballType = 'run';
                }
                
                ballItem.innerHTML = `
                    <div class="ball-number">${ballsToShow.length - index}</div>
                    <div class="ball-value">${ballValue}</div>
                    <div class="ball-type">${ballType}</div>
                `;
                
                container.appendChild(ballItem);
            });
            
            const emptySlots = 6 - ballsToShow.length;
            for (let i = 1; i <= emptySlots; i++) {
                const ballItem = document.createElement('div');
                ballItem.className = 'ball-item';
                ballItem.innerHTML = `
                    <div class="ball-number">${ballsToShow.length + i}</div>
                    <div class="ball-value">-</div>
                    <div class="ball-type">-</div>
                `;
                container.appendChild(ballItem);
            }
        }
        
        // অ্যাকটিভিটি লিস্ট আপডেট
        function updateActivityList(runLog) {
            const activityList = document.getElementById('activityList');
            activityList.innerHTML = '';
            
            const recentLogs = runLog.slice(-8).reverse();
            
            if (recentLogs.length === 0) {
                const emptyItem = document.createElement('div');
                emptyItem.className = 'activity-item';
                emptyItem.innerHTML = `
                    <span class="activity-runs">No activity yet</span>
                    <span class="activity-player">-</span>
                `;
                activityList.appendChild(emptyItem);
                return;
            }
            
            recentLogs.forEach(log => {
                const activityItem = document.createElement('div');
                activityItem.className = 'activity-item';
                
                let runsText = "";
                if (log.isWicket) {
                    runsText = 'Wicket';
                } else if (log.runs === 0 && log.extraType === 'none') {
                    runsText = 'Dot ball';
                } else if (log.runs > 0) {
                    runsText = `${log.runs} run${log.runs !== 1 ? 's' : ''}`;
                } else if (log.extraType === 'wide') {
                    runsText = `Wide +${log.extraRuns}`;
                } else if (log.extraType === 'noball') {
                    runsText = `No ball +${log.extraRuns}`;
                } else if (log.extraType === 'bye') {
                    runsText = `Bye +${log.runs || 1}`;
                } else if (log.extraType === 'legbye') {
                    runsText = `Leg bye +${log.runs || 1}`;
                } else {
                    runsText = `${log.extraType}`;
                }
                
                activityItem.innerHTML = `
                    <span class="activity-runs">${runsText}</span>
                    <span class="activity-player">${log.batsman}</span>
                `;
                
                activityList.appendChild(activityItem);
            });
        }
        
        // পেজ লোড হলে
        document.addEventListener('DOMContentLoaded', function() {
            console.log("Display panel loaded, initializing...");
            
            // ট্যাব সিস্টেম সেটআপ
            setupTabs();
            
            // প্রিভিয়াস ডাটা স্টোরেজ ইনিশিয়ালাইজ
            window.previousMatchData = {};
            
            // প্রথম আপডেট
            updateDisplay();
            
            // প্রতি সেকেন্ডে আপডেট চেক
            setInterval(updateDisplay, 1000);
            
            console.log("Display panel initialized successfully");
        });
    </script>
</body>
</html>
