# UltraChart – グラフに出力されるデータの順番

UltraChart に表示されるデータの順番は、バインドしたデータの順番で決まることを確認するサンプルです。
表示順を変えたいときは、バインドする `DataTable` の列と行を、表示したい順に定義します。
このサンプルは、列と行を A、B、C、D の順に並べたデータと、D、C、B、A の順に並べたデータを、ボタンで切り替えてバインドします。

詳しい解説は、KB 記事「[UltraChart – グラフに出力されるデータの順番](https://kb.jp.infragistics.com/?p=9455)」を参照してください。

## ポイント

- [KB9455_DataDisplayOrder_WindowsFormsApp1/.../Form1.cs](KB9455_DataDisplayOrder_WindowsFormsApp1/KB9455_DataDisplayOrder_WindowsFormsApp1/Form1.cs): Windows Forms 版。昇順と降順の `DataTable` を作り、2 つのボタンで `ultraChart1.DataSource` を切り替えて `DataBind()` します。
- [KB9455_DataDisplayOrder_WebApplication1/.../WebForm1.aspx.cs](KB9455_DataDisplayOrder_WebApplication1/KB9455_DataDisplayOrder_WebApplication1/WebForm1.aspx.cs): Web Forms 版。同じデータをセッションに保持し、ボタンで切り替えます。

## 実行方法

Windows Forms 版は、Visual Studio でソリューション (`KB9455_DataDisplayOrder_WindowsFormsApp1/KB9455_DataDisplayOrder_WindowsFormsApp1.sln`) を開いて実行してください。Web Forms 版は、ASP.NET Web アプリケーションのソリューション (`KB9455_DataDisplayOrder_WebApplication1/KB9455_DataDisplayOrder_WebApplication1.sln`) を、Visual Studio で開いて実行してください。
ターゲットフレームワークはすべて .NET Framework 4.8 で、Infragistics の 22.1 のアセンブリ (`Infragistics4.Win.UltraWinChart.v22.1`、`Infragistics45.WebUI.UltraWebChart.v22.1` など) を参照します。実行には、Infragistics Ultimate UI for Windows Forms と Ultimate UI for ASP.NET のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
