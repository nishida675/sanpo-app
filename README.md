これは Next.js プロジェクトで、  
`create-next-app` を使って作成されています。

## はじめに（Getting Started）

まず、開発サーバーを起動します。

```bash
npm run dev
# または
yarn dev
# または
pnpm dev
# または
bun dev
```

ブラウザで
http://localhost:3000

を開くと、実行結果を確認できます。


## フォルダ構成
- app   
  アプリのファイルが格納されています。  
  - (page)  
    ページごとのファイルが格納されています。
    - legal  
      アプリ規約等
      - privacy  
        プライバシーポリシー
      - terms  
        利用規約
  - components  
    部品の集合  
    - hooks  
      React のカスタムフックを格納します。    
      状態管理やデータ取得など、再利用可能なロジックをまとめています。  
    - model  
      DBとのやりとり？    
    - provider  
      プロバイダー  
    - ui  
      uiの部品の集まり  
  - lib
    firebaseの設定  
  - api  
　　DBとのやり取り
       
      
    
