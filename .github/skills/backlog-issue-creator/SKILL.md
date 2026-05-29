---
name: backlog-issue-creator
description: Backlog の Issue を作成するスキルです。
tools: [execute, read, edit, search, web, 'backlog/*', todo]
---

## 概要

このスキルは Backlog の Issue を作成するためのものです。  
指定されたプロジェクトに対して、デモ用の Issue を作成します。  
Backlog MCP サーバーを使用して、Backlog を操作します。

## パラメーター

- プロジェクトキー: Issue を作成するプロジェクトのキーを指定します。指定必須です。

## 処理

1. Backlog MCP Server を起動し、指定のキーのプロジェクトに接続します。
2. Backlog MCP サーバーでプロジェクトにデモ用の Issue を作成します。内容はソフトウェア開発に関する一般的な質問とします。
3. Backlog MCP サーバーで作成した Issue の URL をユーザーに報告します。