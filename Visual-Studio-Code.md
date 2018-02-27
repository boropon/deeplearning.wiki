### 1. Visual Studio Codeのダウンロードとインストール  
　　https://code.visualstudio.com/download  
### 2. Python拡張機能のインストール  
　　左の拡張機能->pythonで検索->Microsoftが出しているPython拡張機能をインストールする。  
　　再読み込みボタンを押して、拡張機能を有効にする。  
### 3. （必要に応じて）Pythonのインストール  
　　https://www.python.org/downloads/  
　　Pythonとpipのインストールディレクトリにパスを通す。（インストーラに設定させることも可能）  
　　機械学習用のマシンに入っているPythonが3.5.2なので、3.5.2が無難。  
　　必ず64bit用をインストールする。（Tensorflowが64bitにしか対応していない。）
### 4. （必要に応じて）PyLintのインストール
　　ターミナルから以下のコマンドを実行する。  
　　> pip install pylint  
### 5. （必要に応じて）フォーマッタのインストール  
　　ターミナルから以下のコマンドを実行する。  
　　> pip install autopep8  
### 6. Python拡張機能とPython, pylintの関連付け  
　　コマンドパレットを開く->Pythonインタプリターを選択->3.でインストールしたPythonを選択する。  
　　コマンドパレットを開く->Select Linter->4.でインストールしたpylintを選択する。  
### 7. その他必要なライブラリのインストール  
　　tensorflow等をpipでインストールする。  
　　> pip install tensorflow  
　　> pip install matplotlib  
　　> pip install h5py  
　　> pip install pillow  
　　> pip install scipy  
### 8. その他情報
　　デバッグ実行時の設定（launch.json）  
　　https://qiita.com/bigengelt/items/780440a146e6a3bdffd4  