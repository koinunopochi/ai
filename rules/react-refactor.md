# refactor-rule

リファクタリング時のルールです。リファクタリングをする場合は、下記に記されるルールに従ってください。

## 実行の流れ

```mermaid
flowchart TB
    Start([リファクタリング開始])
    
    %% ブランチ確認フェーズ
    Start --> CheckBranch[現在のブランチ確認<br/>git branch --show-current]
    CheckBranch --> FindBase[基準ブランチとの分岐点特定<br/>git merge-base HEAD<br/>develop/staging/master/main]
    FindBase --> GetDiff[変更ファイル一覧取得<br/>git diff --name-only 分岐点]
    GetDiff --> TargetFiles[リファクタリング対象<br/>ファイルリスト作成]
    
    %% コードベース理解フェーズ
    TargetFiles --> UnderstandCode[既存コードベース理解]
    UnderstandCode --> CheckStyle{プロジェクトの<br/>スタイル確認}
    
    CheckStyle --> StyleAnalysis[確認項目:<br/>・命名規則<br/>・ディレクトリ構造<br/>・状態管理パターン<br/>・コンポーネント設計<br/>・既存のカスタムフック]
    
    StyleAnalysis --> ReadDocs{ドキュメント/<br/>README確認}
    ReadDocs --> ExistingPatterns[既存パターンの把握:<br/>・エラーハンドリング方法<br/>・API通信パターン<br/>・スタイリング方法<br/>・テスト記述方法]
    
    %% useEffectガイドライン確認
    ExistingPatterns --> ReadEffectGuide[react.dev/learn/<br/>you-might-not-need-an-effect<br/>ガイドライン熟読]
    ReadEffectGuide --> EffectRules[正しい使い方を理解:<br/>・外部システムとの同期のみ<br/>・計算可能な値は使わない<br/>・イベントハンドラで処理可能なものは移動]
    
    EffectRules --> InitCheck{初期チェック}
    
    %% 初期チェック
    InitCheck --> LintTest[npm run lint & test 実行]
    
    LintTest --> LintError{Lintエラー?}
    LintError -->|あり| AutoFix[Linter自動修正を試行]
    AutoFix --> ManualFix{修正完了?}
    ManualFix -->|いいえ| ManualLintFix[手動でLintエラー修正<br/>※既存スタイルに合わせる]
    ManualLintFix --> LintTest
    ManualFix -->|はい| TestCheck
    LintError -->|なし| TestCheck{テスト通過?}
    
    TestCheck -->|いいえ| FixTest[テスト修正<br/>※既存のテストパターンに従う]
    FixTest --> LintTest
    TestCheck -->|はい| Analysis
    
    %% 分析フェーズ（対象ファイルのみ）
    Analysis[対象ファイルの<br/>コード分析開始]
    Analysis --> CheckTargetFile{次の対象<br/>ファイルあり?}
    CheckTargetFile -->|なし| BrowserCheck
    CheckTargetFile -->|あり| FileAnalysis[ファイル分析]
    
    %% useEffectチェック
    FileAnalysis --> CheckEffect{useEffect<br/>使用あり?}
    CheckEffect -->|あり| ValidateEffect{ガイドラインに<br/>沿っているか?}
    ValidateEffect -->|いいえ| RefactorEffect[useEffect修正:<br/>・不要なものは削除<br/>・計算は外に移動<br/>・イベントハンドラへ移動]
    RefactorEffect --> CommitEffect[git add -p で<br/>細かくコミット]
    ValidateEffect -->|はい| CheckSize
    CheckEffect -->|なし| CheckSize
    CommitEffect --> CheckSize
    
    %% サイズチェック
    CheckSize{ファイル/関数<br/>サイズ適切?}
    CheckSize -->|300行以上| SplitFile[ファイル分割<br/>・コンポーネント分離<br/>・カスタムフック抽出<br/>※既存の構造に合わせる]
    CheckSize -->|30行以上の関数| SplitFunction[関数分割<br/>・ロジック簡略化<br/>※既存の抽象化レベルに合わせる]
    CheckSize -->|適切| CheckPerformance
    
    SplitFile --> CommitSplit[git add -p で<br/>細かくコミット]
    SplitFunction --> CommitSplit
    CommitSplit --> CheckPerformance
    
    %% パフォーマンス最適化
    CheckPerformance{パフォーマンス<br/>問題あり?}
    CheckPerformance -->|あり| OptimizePerf[最適化実施<br/>・memo/useMemo/useCallback<br/>・不要な再レンダリング削除<br/>※既存の最適化パターンに従う]
    OptimizePerf --> CommitPerf[git add -p で<br/>細かくコミット]
    CheckPerformance -->|なし| CheckState
    CommitPerf --> CheckState
    
    %% 状態管理
    CheckState{状態管理<br/>改善必要?}
    CheckState -->|あり| RefactorState[状態管理改善<br/>・useReducerへの統合<br/>・カスタムフック化<br/>・prop drilling解消<br/>※既存の状態管理に合わせる]
    RefactorState --> CommitState[git add -p で<br/>細かくコミット]
    CheckState -->|なし| CheckTargetFile
    CommitState --> CheckTargetFile
    
    %% ブラウザ確認
    BrowserCheck[Chrome DevToolsで<br/>UI/エラー確認<br/>MCP利用]
    BrowserCheck --> BrowserError{問題あり?}
    BrowserError -->|あり| FixUI[UI/エラー修正<br/>※既存のUIパターンを維持]
    FixUI --> CommitUI[git add -p で<br/>細かくコミット]
    CommitUI --> FinalCheck
    BrowserError -->|なし| FinalCheck
    
    %% 最終確認
    FinalCheck[最終確認<br/>npm run lint & test]
    FinalCheck --> FinalError{エラー?}
    FinalError -->|あり| Analysis
    FinalError -->|なし| StyleConsistency
    
    %% スタイル一貫性チェック
    StyleConsistency{既存コードとの<br/>一貫性OK?}
    StyleConsistency -->|いいえ| AdjustStyle[スタイル調整<br/>既存パターンに合わせる]
    AdjustStyle --> CommitStyle[git add -p で<br/>細かくコミット]
    CommitStyle --> FinalCheck
    StyleConsistency -->|はい| CodeReview
    
    %% コードレビュー
    CodeReview{コードレビュー<br/>他に改善点?}
    CodeReview -->|あり| Analysis
    CodeReview -->|なし| Complete([リファクタリング完了])
    
    %% スタイル設定
    classDef startEnd fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
    classDef process fill:#2196F3,stroke:#1565C0,stroke-width:2px,color:#fff
    classDef decision fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
    classDef commit fill:#9C27B0,stroke:#6A1B9A,stroke-width:2px,color:#fff
    classDef understanding fill:#00BCD4,stroke:#00838F,stroke-width:2px,color:#fff
    classDef git fill:#F44336,stroke:#B71C1C,stroke-width:2px,color:#fff
    
    class Start,Complete startEnd
    class Analysis,LintTest,BrowserCheck,FinalCheck,RefactorEffect,SplitFile,SplitFunction,OptimizePerf,RefactorState,FixUI,FixTest,ManualLintFix,AutoFix,AdjustStyle,FileAnalysis process
    class InitCheck,LintError,ManualFix,TestCheck,CheckEffect,CheckSize,CheckPerformance,CheckState,BrowserError,FinalError,CodeReview,CheckStyle,ReadDocs,StyleConsistency,CheckTargetFile,ValidateEffect decision
    class CommitEffect,CommitSplit,CommitPerf,CommitState,CommitUI,CommitStyle commit
    class UnderstandCode,StyleAnalysis,ExistingPatterns,ReadEffectGuide,EffectRules understanding
    class CheckBranch,FindBase,GetDiff,TargetFiles git
```

