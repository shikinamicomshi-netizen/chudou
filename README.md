<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎁 TikTok Lite ポイント即獲得</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, sans-serif;
            background: linear-gradient(135deg, #FF0050 0%, #00F2EA 100%);
            color: white;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            text-align: center;
        }
        
        .tap-area {
            width: 300px;
            height: 300px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            margin: 30px 0;
            cursor: pointer;
            border: 3px dashed rgba(255, 255, 255, 0.5);
            transition: transform 0.3s;
        }
        
        .tap-area:active {
            transform: scale(0.95);
            background: rgba(255, 255, 255, 0.3);
        }
        
        .tap-text {
            font-size: 24px;
            font-weight: bold;
            margin-top: 20px;
        }
        
        .status {
            margin: 20px;
            padding: 15px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 15px;
            min-width: 80%;
            min-height: 60px;
        }
        
        .fallback {
            display: none;
            margin-top: 30px;
            animation: fadeIn 0.5s;
        }
        
        .btn {
            background: white;
            color: #FF0050;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            margin: 10px;
            transition: transform 0.2s;
        }
        
        .btn:active {
            transform: scale(0.95);
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
    </style>
</head>
<body>
    <h1>💰 TikTok Lite 限定特典</h1>
    <p>最大8,580円分ポイント獲得チャンス！</p>
    
    <div class="tap-area" id="tapArea">
        <div style="font-size: 60px;">👇</div>
        <div class="tap-text">ここを強くタップ！</div>
        <div style="font-size: 14px; opacity: 0.8;">長押し推奨</div>
    </div>
    
    <div class="status" id="status">
        画面中央をタップしてください
    </div>
    
    <div class="fallback" id="fallback">
        <h3>📱 手動で進む場合：</h3>
        <p>1. TikTok Liteアプリを開く</p>
        <p>2. 招待コード入力画面で以下を入力：</p>
        <div style="background: white; color: black; padding: 10px; border-radius: 10px; margin: 15px; font-weight: bold; letter-spacing: 1px;">
            ZSHovTGXACKeR-94XGE
        </div>
        <button class="btn" onclick="copyCode()">コードをコピー</button>
        <button class="btn" onclick="openAppStore()">TikTok Liteをダウンロード</button>
    </div>

    <script>
        const INVITE_CODE = "ZSHovTGXACKeR-94XGE";
        let linkAttempted = false;
        
        function updateStatus(text) {
            document.getElementById('status').innerHTML = text;
        }
        
        function copyCode() {
            navigator.clipboard.writeText(INVITE_CODE);
            updateStatus('✅ コードをコピーしました！');
        }
        
        function openAppStore() {
            window.location.href = 'https://apps.apple.com/jp/app/tiktok-lite/id1477032403';
        }
        
        // iOSのユーザージェスチャー内でディープリンクを実行する関数
        function executeDeepLink() {
            if (linkAttempted) return;
            linkAttempted = true;
            
            updateStatus('🔗 アプリ起動を試みています...');
            
            // パターン1: Universal Link (最も優先)
            const universalLink = `https://www.tiktok.com/lite/invite/${INVITE_CODE}`;
            
            // パターン2: ネイティブディープリンク
            const deepLink = `tiktoklite://invite/${INVITE_CODE}`;
            
            // パターン3: Intent URL
            const intentUrl = `intent://invite/${INVITE_CODE}#Intent;scheme=tiktoklite;package=com.zhiliaoapp.musically.go;end`;
            
            // まずUniversal Linkを試す
            updateStatus('パターン1/3 実行中...');
            window.location.href = universalLink;
            
            // 2秒後にディープリンクを試す
            setTimeout(() => {
                if (!document.hidden) {
                    updateStatus('パターン2/3 実行中...');
                    window.location.href = deepLink;
                    
                    // さらに2秒後にIntent URL
                    setTimeout(() => {
                        if (!document.hidden) {
                            updateStatus('パターン3/3 実行中...');
                            window.location.href = intentUrl;
                            
                            // すべて失敗したらフォールバック表示
                            setTimeout(() => {
                                if (!document.hidden) {
                                    updateStatus('自動起動に失敗しました<br>手動でコードを入力してください');
                                    document.getElementById('fallback').style.display = 'block';
                                }
                            }, 2000);
                        }
                    }, 2000);
                }
            }, 2000);
        }
        
        // タップエリアのイベント
        const tapArea = document.getElementById('tapArea');
        
        // タップ開始時に実行
        tapArea.addEventListener('touchstart', function(e) {
            e.preventDefault();
            updateStatus('👆 タップを検知...離さないでください');
        });
        
        // タップ終了時に実行（ここがユーザージェスチャー！）
        tapArea.addEventListener('touchend', function(e) {
            e.preventDefault();
            executeDeepLink();
        });
        
        // クリックでも（デスクトップ用）
        tapArea.addEventListener('click', function(e) {
            e.preventDefault();
            executeDeepLink();
        });
        
        // ページ表示後、10秒経ったら自動実行
        setTimeout(() => {
            if (!linkAttempted) {
                updateStatus('⏰ 自動実行開始...');
                executeDeepLink();
            }
        }, 10000);
        
        // バックグラウンド遷移を検知
        document.addEventListener('visibilitychange', function() {
            if (document.hidden) {
                updateStatus('✅ アプリ起動成功！');
            }
        });
    </script>
</body>
</html>
