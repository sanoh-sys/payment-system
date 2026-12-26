# Payment System

## 概要
Java / Spring Bootを使用した、コード決済を想定するウォレット型決済システムです。
ユーザーの残高管理、決済処理、決済履歴管理などの機能をREST APIとして提供することを目指しています。

## 主な機能
※各機能は順次実装・追記予定です。

## 使用技術
- Java
- Spring Boot
- Oracle Database
- REST API
- Git / GitHub

## システム構成
Client
  | HTTP / JSON
  v
Spring Boot
  | SQL
  v
Oracle Database

## 設計方針
- REST APIを利用した機能提供
- Controller / Service / Repositoryによる責務分離
- トランザクション管理によるデータ整合性の確保
- 決済処理における二重実行防止
- 例外処理および入力値検証

## 開発状況
現在、基本機能の設計・実装を進めています。

## 注意事項
本システムは架空の残高を扱う決済シミュレーションです。
実際の金銭移動や外部決済サービスとの接続は行いません。