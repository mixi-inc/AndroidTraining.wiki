この章では、より発展的な Java の活用と実践について簡単に解説します。  
数々の API の使い方と合わせて、様々なプラクティスやイディオムについても含まれます。

参考：[Effective Java](http://amzn.to/Sr8iPe)

## 目次

- [マルチスレッド](#マルチスレッド)
  - スレッドプール
  - 遅延初期化
    - スレッドセーフでない実装
    - Double Checked Locking
    - Initialization-on-demand Holder
  - 同期化を支援する仕組み
  - 原子性と可視性
- [データ構造](#データ構造)
  - Defensive Copying
  - Builder パターン
- [参照の管理](#参照の管理)
  - WeakReference
  - WeakHashMap
- [列挙型の活用](#列挙型の活用)
  - Singleton パターン
  - Strategy パターン
  - Enum Factory パターン
  - 列挙型とコレクションフレームワーク
- [アノテーション](#アノテーション)
- [New I/O](#New I/O)
  - バッファ
  - チャネル
- [New I/O2](#New I/O2)
  - 非同期チャネル

## マルチスレッド

### スレッドプール

Android を始めとして、各種の GUI を構築するアプリケーションでは、UI Thread(Main Thread) をブロックする各種の処理のためのスレッド(Worker Thread)を用いた非同期処理を実装する。

UI のイベントに応じてネットワークやデータベース等へアクセスする頻度が高いアプリケーションの場合、イベントが発生するごとに新規に`Thread`を立ち上げて動作させると、パフォーマンスの問題が発生する。

そこで、ある程度`Thread`のインスタンスをプールしておき、適宜インスタンスを使いまわしていく仕組みとして、`ThreadPoolExecutor`を用いる。

この仕組は Android の標準の非同期処理フレームワークである`AsyncTask`でも用いられている。

`TODO: Sample code here`

### 遅延初期化

#### スレッドセーフでない実装

#### Double Checked Locking

#### Initialization-on-demand Holder

### 同期化を支援する仕組み

### 原子性と可視性

## データ構造

### Defensive Copying

### Builder パターン

## 参照の管理

### WeakReference

### WeakHashMap

## 列挙型の活用

### Singleton パターン

### Strategy パターン

### Enum Factory パターン

### 列挙型とコレクションフレームワーク

## アノテーション

## New I/O

### バッファ

### チャネル

## New I/O2

### 非同期チャネル