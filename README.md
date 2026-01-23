<!DOCTYPE html>
<html>
<head>
    <title>🎁 TikTok Liteポイント獲得</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: -apple-system, BlinkMacSystemFont, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            min-height: 100vh;
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        .container { 
            text-align: center; 
            max-width: 400px;
            width: 100%;
        }
        .logo { font-size: 50px; margin-bottom: 20px; }
        .loading { 
            margin: 30px 0; 
            font-size: 18px;
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0% { opacity: 0.6; }
            50% { opacity: 1; }
            100% { opacity: 0.6; }
        }
        .manual-btn {
            background: linear-gradient(45deg, #FF0050, #00F2EA);
            color: white;
            border: none;
            padding: 18px 40px;
            border-radius: 30px;
            font-size: 20px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 30px;
            width: 100%;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            transition: transform 0.2s;
        }
        .manual-btn:active { transform: scale(0.98); }
        .instructions {
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            padding: 20px;
            margin-top: 30px;
            font-size: 14px;
            text-align: left;
        }
        .highlight { background: yellow; color: black; padding: 2px 6px; border-radius: 4px; }
        .hidden { display: none; }
    </style>
</head>
<body>
    <div class="container">
        <div class="logo">🎁</div>
        <h1>ポイントGET確定！</h1>
        <p style="margin-top: 10px;">自動的に処理を開始します...</p>
        
        <div class="loading" id="loading">
            ⏳ アプリを起動中...
        </div>
        
        <!-- 自動操作失敗時に表示 -->
        <button class="manual-btn hidden" id="manualBtn">
            こちらをタップして獲得！
        </button>
        
        <div class="instructions hidden" id="instructions">
            <h3>💡 手動で進む場合：</h3>
            <p>1. 上のボタンをタップ</p>
            <p>2. 「TikTok Liteで開きますか？」と出たら <span class="highlight">「開く」</span></p>
            <p>3. 青い「TikTok Liteをダウンロードする」ボタンをタップ</p>
            <p>4. ポイント獲得完了！ 🎉</p>
        </div>
    </div>

    <script>
        // ====================== ここを必ず変更！ ======================
        const YOUR_INVITE_CODE = "https://lite.tiktok.com/t/ZSHEvJ9C94Pt3-3gSd2/";
        // ===========================================================
        
        // ディープリンクパターン
        const patterns = [
            `tiktoklite://invite/${ZSHEvJ9C94Pt3-3gSd2/}`,
            `tiktoklite://referral/join?code=${ZSHEvJ9C94Pt3-3gSd2/}`,
            `tiktoklite://?type=invite&code=${ZSHEvJ9C94Pt3-3gSd2}`,
            `https://www.tiktok.com/lite/invite/${ZSHEvJ9C94Pt3-3gSd2}`
        ];
        
        let currentPattern = 0;
        let deepLinkAttempted = false;
        
        function attemptDeepLink() {
            if (currentPattern >= patterns.length) {
                // すべて失敗
                showManualButton();
                return;
            }
            
            const link = patterns[currentPattern];
            console.log(`試行 ${currentPattern + 1}: ${link}`);
            
            // ディープリンク実行
            window.location.href = link;
            
            // 成功チェック
            setTimeout(() => {
                if (!deepLinkAttempted && document.hasFocus()) {
                    console.log(`パターン ${currentPattern + 1} 失敗`);
                    currentPattern++;
                    attemptDeepLink();
                }
            }, 800);
        }
        
        function showManualButton() {
            document.getElementById('loading').classList.add('hidden');
            document.getElementById('manualBtn').classList.remove('hidden');
            document.getElementById('instructions').classList.remove('hidden');
            
            // 手動ボタンの設定
            document.getElementById('manualBtn').onclick = function() {
                window.location.href = `https://www.tiktok.com/lite/invite/${YOUR_INVITE_CODE}`;
            };
        }
        
        // ページ表示時に自動実行
        window.addEventListener('load', function() {
            // ユーザー操作をトリガーにするために、透明オーバーレイ
            const overlay = document.createElement('div');
            overlay.style.cssText = `
                position: fixed;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;
                background: transparent;
                z-index: 999;
            `;
            overlay.onclick = function() {
                if (!deepLinkAttempted) {
                    deepLinkAttempted = true;
                    attemptDeepLink();
                }
                document.body.removeChild(overlay);
            };
            document.body.appendChild(overlay);
            
            // 5秒経っても反応なかったら手動ボタン表示
            setTimeout(() => {
                if (!deepLinkAttempted) {
                    showManualButton();
                }
            }, 5000);
        });
        
        // ページがバックグラウンドに行ったら成功と判断
        document.addEventListener('visibilitychange', function() {
            if (document.hidden) {
                deepLinkAttempted = true;
                console.log('アプリ起動成功？');
            }
        });
    </script>
</body>
</html>
