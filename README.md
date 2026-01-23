<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎁 ポイント獲得</title>
</head>
<body>
    <script>
        // 複数のリダイレクトパターン
        const patterns = [
            // オリジナル（効かないかも）
            'https://www.tiktok.com/lite/invite/ZSHovTGXACKeR-94XGE',
            
            // 短縮URL経由（Bitlyなどで作成）
            'https://bit.ly/xxxxxx',  // ← ここにあなたの短縮URL
            'https://tinyurl.com/xxxx',
            
            // 独自ドメイン経由（Netlifyなど）
            'https://tiktok-invite.netlify.app/redirect',
            
            // 直接アプリストアへ（最後の手段）
            'https://apps.apple.com/jp/app/tiktok-lite/id1477032403'
        ];
        
        // 順番に試行
        let index = 0;
        function tryRedirect() {
            if (index < patterns.length) {
                console.log('試行:', patterns[index]);
                window.location.href = patterns[index];
                index++;
                setTimeout(tryRedirect, 1500);
            }
        }
        
        // 即実行
        tryRedirect();
    </script>
</body>
</html>
