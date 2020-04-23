# Lesson 1
* Jika code di Job berubah, queue harus di-restart.
* Gunakan database driver. Tidak perlu Redis.
* Jika mau melakukan dependency injection (code Service Provider) ke Job, bukan di constructor seperti di Controller tapi di method handle.

# Lesson learn 2 - testing queue:
* Jika menggunakan REST API (contoh: `/api/test/job`), kemudian dispatch job, antrian job akan duplicate. Hingga saat ini saya tidak tahu penyebabnya.
* Jika menggunakan scheduler, kemudian dispatch job, antrian job hanya 1 sesuai yang diinginkan.

Contoh testing queue dengan REST API

```
class TestApi extends Controller
{
    public function getIssue(Request $request)
    {
        $params = [
            'state' => 'all',
            'page' => 1,
            'per_page' => 100
        ];

        dispatch(new IssueJob($params));
        return response()->json(['success' => 0]);
    }
}
```

Contoh testing queue dengan Scheduler

```
<?php

namespace App\Console;

use App\Jobs\IssueJob;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Console\Kernel as ConsoleKernel;

class Kernel extends ConsoleKernel
{
    protected $commands = [
        //
    ];

    protected function schedule(Schedule $schedule)
    {
        $repos = [
            '/repos/ciheul/mitratel-kpku/issues',
            '/repos/ciheul/mitratel-hcm/issues',
            '/repos/ciheul/qim/issues',
            '/repos/ciheul/prasimpro/issues',
            '/repos/ciheul/simpro/issues',
            '/repos/ciheul/simpro-2/issues',
        ];

        foreach ($repos as $repo) {
            $schedule->job(new IssueJob($repo, [
                'state' => 'all',
                'page' => 1,
                'per_page' => 100
            ]))->everyMinute();
        }
    }

    protected function commands()
    {
        $this->load(__DIR__.'/Commands');

        require base_path('routes/console.php');
    }
}

```

Contoh code Job yang dipanggil oleh REST API Controller atau Scheduler di atas

```
<?php

namespace App\Jobs;

use App\Services\Github\IssueInterface as Issue;
use DB;
use GuzzleHttp;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Carbon;

class IssueJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $pathname;
    protected $params;

    /**
     * Create a new job instance.
     *
     * @return void
     */
    public function __construct($pathname, $params)
    {
        $this->pathname = $pathname;
        $this->params = $params;
    }

    /**
     * Execute the job.
     *
     * @return void
     */
    public function handle(Issue $issue)
    {
        // tarik data dari github dan save ke database
        $issues = $issue->get($this->pathname, $this->params);
        $issue->store($issues);

        // ketika jumlahnya maximum pagination
        // buat job baru untuk halaman berikutnya
        if (count($issues) == $this->params['per_page']) {
            $this->params['page'] += 1;
            dispatch(new IssueJob($this->pathname, $this->params));
        }
    }
}
```

* Jika butuh passing parameter, tambahkan parameter di method `contructor`.
* Jika butuh Service Provider, tambahkan parameter di method `handle`.
* Jika ingin menambah antrian job setelah job (recursive), ternyata juga bisa. Dapat dilihat ada `dispatch` di dalam file Job di atas


# Project Implementation Practice
Dokumentasi ini menjelaskan contoh kasus dalam pembuatan logic reporting / exporting data dari database ke dalam file reporting seperti Word, PDF, dan excel file. Reporting sering kali menggunakan resource yang cukup besar saat memproses data, bahkan sering terjadi timeout saat melakukan proses data yang besar, belum lagi kalau resource diakses oleh banyak user. Solusi yang dapat dilakukan dengan keterbatasan server, maka kita akan menggunakan task queue. 

## Task Queue - Database Driver in Windows Operating System

Task Queue dengan Database Driver disini adalah untuk menyimpan request sementara ke dalam database.
Informasi request data disimpan berupa payload yang nantinya akan di proses secara bergilir sesuai urutannya.

Langkah pertama yang harus di lakukan untuk menggunakan queue dengan database drive yaitu membuat table migration jobs.

Cara membuat table migration  jobs dengan command:
`php artisan queue:table`

Lalu membuat table migration `failed_jobs`. Table failed_jobs ini digunakan untuk melihat informasi error yang terjadi ketika queue sedang memproses data dari table jobs.

Cara membuat table failed_jobs dengan command: 
`php artisan queue:failed_table`

Lalu migrate table yang sudah dibuat tadi.

Command:
`php artisan migrate`
_Note: pastikan migrate sudah sesuai dengan kebutuhan database project._

Ubah config pada file .env, config yang harus di ubah adalah QUEUE_CONNECTION.
Ubah menjadi QUEUE_CONNECTION=database

![image](https://user-images.githubusercontent.com/47629624/80012052-ec547280-84f6-11ea-9b33-97d8d7324a3b.png)

Kemudian lanjut ke tahap pembuatan **file jobs**. File jobs ini nantinya akan digunakan untuk menampung code untuk background proses dari perintah perintah yang ingin dilakukan. contohnya untuk menampung proses export word.

Cara membuat file jobs dengan command: 
`php artisan make:job "nama file tanpa kutip"`

example : `php artisan make:job wordExporterProcess`

Setelah itu kita dapat memberikan code brackground proses yang kita inginkan.
Contoh dari code yang saya buat adalah proses upload gambar ke dalam folder public/thumbs. 

contoh code pada file jobs dengan nama ProcessImageThumbnails.php:
```
<?php
// app/Jobs/ProcessImageThumbnails.php
namespace App\Jobs;

use App\Image as ImageModel;
use Illuminate\Bus\Queueable;
use Illuminate\Queue\SerializesModels;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Support\Facades\DB;

class ProcessImageThumbnails implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $image;

    /**
     * Create a new job instance.
     *
     * @return void
     */
    public function __construct(ImageModel $image)
    {
        $this->image = $image;
    }

    /**
     * Execute the job.
     *
     * @return void
     */
    public function handle()
    {
        // mengambil path image yang sudah di simpane ke dalam table image
        $image = $this->image;
        $full_image_path = public_path($image->org_path);
        $resized_image_path = public_path('thumbs' . DIRECTORY_SEPARATOR .  $image->org_path);

        // membuat gambar thumbs dari gambar aslinya 
        $img = \Image::make($full_image_path)->resize(300, 200);
        $img->save($resized_image_path);
    }
} 
```
Lalu berikan code pada controller untuk memanggil class jobs yang sudah dibuat tadi.

contoh code yang sudah saya buat pada controller dengan nama ImageUploader.php:
```
<?php

namespace App\Http\Controllers\Kpku;

use Illuminate\Http\Request;

use App\Image;

// memanggil class jobs yang sudah di buat
use App\Jobs\ProcessImageThumbnails;

use Illuminate\Support\Facades\Redirect;
use App\Http\Controllers\Controller;
use Validator;

class ImageUploader extends Controller
{
    public function get()
    {
        return view ('UploadImage');
    }

    public function post(Request $request)
    {
        $this->validate($request, [
            'demo_image' => 'required|image|mimes:jpeg,png,jpg,gif,svg|max:2048',
        ]);
        $image = $request->file('demo_image');
        $input['demo_image'] = time().'.'.$image->getClientOriginalExtension();
        $destinationPath = public_path('/images');
        $image->move($destinationPath, $input['demo_image']);

        // untuk menyimpan path ke dalam table image
        $image = new Image;
        $image->org_path = 'images' . DIRECTORY_SEPARATOR . $input['demo_image'];
        $image->save();

        // melakukan upload gambar dengan queue
        // memanggil class ProcessImageThumbnails
        // $image contoh parameter yang di oper ke dalam jobs
        ProcessImageThumbnails::dispatch($image);

        dd(dispatch($image));

        // return Redirect::to('image/index')->with('message', 'Image uploaded successfully!');
    }
}

```

contoh code html UploadImage
```
<!DOCTYPE html>
<html lang="{{ config('app.locale') }}">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="csrf-token" content="{{ csrf_token() }}" />
    <title>Laravel</title>
  </head>
  <body>
    <form method="post" action="{{ url('/image/upload') }}" enctype="multipart/form-data">
      <div>
        <input type="file" name="demo_image" />
      </div>
      <br/>
      <div>
        <input type="hidden" name="_token" value="{{ csrf_token() }}">
        <input type="submit" value="Upload Image"/>
      </div>
    </form>
  </body>
</html>
```

Dan contoh route yang sudah saya buat di web.php
```
Route::get('/image', 'Kpku\ImageUploader@get');
Route::post('/image/upload', 'Kpku\ImageUploader@post');
```

Setelah itu jalankan command.
`php artisan queue:work`

Supaya task queue dapat dieksekusi.

Jika command ini tidak di jalankan maka proses queue tersebut akan nyangkut di dalam table jobs.

contoh : 
![image](https://user-images.githubusercontent.com/47629624/80015342-c8dff680-84fb-11ea-8ffa-ef345e6effa7.png)

Tetapi jika perintah `php artisan queue:work` dieksekusi, maka proses queue akan dilakukan dan kemudian data pada table jobs juga menghilang.
![image](https://user-images.githubusercontent.com/47629624/80015526-152b3680-84fc-11ea-8683-6fd8d9bbfc9a.png)

Jika proses queue berhasil dilakukan akan muncul tampilan seperti ini pada command line.
![image](https://user-images.githubusercontent.com/47629624/80015690-53c0f100-84fc-11ea-88cc-29e2398b8922.png)

Apabila proses queue gagal maka tampilan command line akan menjadi seperti ini. 
![image](https://user-images.githubusercontent.com/47629624/80015880-94206f00-84fc-11ea-862c-371fc6a0faf9.png)

Dan jika kita ingin melihat informasi error yang terjadi pada proses queue. Kita dapat melihatnya pada table failed_jobs column exception.
![image](https://user-images.githubusercontent.com/47629624/80016097-d8ac0a80-84fc-11ea-8400-236e68cdbe34.png)

Jika di dalam table tidak dapat melihat isi dari column exception, kita dapat copy paste text tersebut ke dalam notepad atau semacamnya.

salah sastu contoh isi dari column exception:

baris ini yang perlu di perhatikan ketika terjadi error.
`Intervention\Image\Exception\NotSupportedException: Command (Saveds) is not available for driver (Gd). `(line 1)

Dan perlu diingat ketika terjadi error pada queue. Setelah kita fixing error tersebut. Kita harus mengulang command `php artisan queue:work`.

Mungkin ini saja yang bisa saya tulis di comment ini.

