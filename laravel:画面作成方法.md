laravelでの画面の作り方
まず、MVCモデルについて。<br>
モデル、ビュー、コントローラーで構成されている。<br>
モデル：ビューとコントローラー以外の役割を担う。今回はデータベース接続で使おうとしているので、ここでは一旦割愛。<br>
ビュー：ウェブサイトのお客さまに見える部分の役割を担う。フロントエンドという部分。<br>
コントローラー：ウェブサイトの裏側の役割を担う部分。<br>
<br>
①routesファイルの編集<br>
ex)<br>
```php
use App\Http\Controllers\SampleController;
```
```php
Route::get('sample/index', [SampleController::class, 'index']);
```
<br><br>
②コントローラーの作成<br>
app/Http/Controllers/SamplelContoroller.phpを作成<br><br>
```php
<?php

namespace App\Http\Controllers;

class SampleController extends Controller {
    public function index() {
        
        return view('Sample.index');
    }
}
```
<br><br>
③viewの作成<br>
resouces/views/Sampleのフォルダを作成。<br>
resouces/views/Sample/index.blade.phpを作成<br>
<br>
適当に文字を打って、それが表示されたら完成。お疲れ様です！！！！！
<br><br>
今回はsample/indexを作ったが、sample/upgradeを作りたい際は、indexのところをupgradeに変えて、追加したら作ることができます。<br>
(ちなみに、indexの部分はactionと言います。コントローラーにindexとupgradeのactionがあります的な感じです。)<br><br>
urlの構成<br>
```php
http://localhost/sample/index
```





