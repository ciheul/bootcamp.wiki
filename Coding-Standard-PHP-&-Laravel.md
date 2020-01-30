## Ringkasan

Coding standard ini disusun untuk menyeragamkan penulisan code di Ciheul Technologies.

Penulisan code dengan gaya yang berbeda-beda akan menyulitkan developer lain untuk melakukan pemeliharaan (maintenance). Lebih parah lagi ketika developer menulis *spaghetti code*, yaitu code yang sulit dibaca. Jika spaghetti code harus di-maintain 6 bulan atau 1 tahun kemudian, sudah sering terjadi developer yang menulis code tersebut juga tidak bisa memahami code yang ditulis.

Code yang sulit dibaca akan membutuhkan waktu sekitar 5 menit hingga 1 jam untuk dipahami developer lain. Dan terpaksa, code harus ditulis ulang (rewrite code) yang malah jadi kerja dua kali. Waktu yang banyak terbuang percuma untuk memahami code dan menulis ulang code, membuat perusahaan menjadi tidak kompetitif. Dalam jangka panjang perlahan-lahan, praktek penulisan code yang tidak standard mendorong perusahaan masuk ke dalam jurang.

Perlu untuk ditekankan mindset berikut, yaitu code ditulis untuk di-maintain developer lain. Jika code review dilakukan oleh team leader dan sangat banyak penulisan code tidak mengikuti coding standar berikut, team leader berhak dan wajib memerintahkan developer terkait untuk menulis ulang code yang tidak jelas.

Dengan demikian, diharapkan code dapat dipahami oleh semua developer. 

## Coding Standard

### Indentation

* Wajib menggunakan 4 spasi untuk PHP (dan 2 spasi untuk HTML, CSS, JS). Dilarang keras menggunakan tab (Tab yang dimaksud bukan tombol Tab di keyboard, melainkan terkait space vs tab).

* Dilarang keras indentasi tiap baris berbeda-beda jumlah spasi (misal: 2 spasi, 3 spasi).

* Dilarang keras mencampuradukkan indentasi spasi dan tab.

* Setting tombol Tab di keyboard agar ketika ditekan mengubah tab menjadi 4 spasi. Dapat dilihat di halaman Konfigurasi Sublime Text (masih dalam penyusunan).

* Inkonsistensi ini merupakan kesalahan paling banyak terjadi. Wajib ditulis ulang.

Bad:

```
if ($status == 0) {
$url = getUrl();
     $filename = getFilename($url);
    $extension = explode('.', $filename)[1];

    if ($extension == 'jpg') {
      saveToDisk($filename);
    }
}
```

Good:

```
if ($status == 0) {
    $url = getUrl();
    $filename = getFilename($url);
    $extension = explode('.', $filename)[1];

    if ($extension == 'jpg') {
        saveToDisk($filename);
    }
}
```

### Variable & Class Attribute

* Variable dan class attribute PHP ditulis secara camelCase, tidak menggunakan c_style. (Kecuali attribute dari database yang menggunakan c_style).

* Hindari penulisan semua huruf besar.

* Penulisan kata jamak dapat menggunakan `s` atau `List`.

* Hindari singkatan (tidak semua developer paham).

* Hindari penulisan hanya 1 huruf (kecuali `$i` dan `$j` yang sudah biasa digunakan untuk looping).

Bad:

```
$Employee

$new_employee

$responseemail

// not yet good receipt
$NYGR

// not yet e-po
$NY_EPO

$t

$len

$req

$res

$employee->first_name
```

Good:

```
$employee

$newEmployee

$responseEmail

$nyGr

$nyEpo

$time

$length

$request

$response

$employee->firstName
```

### Variable Assignment & Associative Array Assignment

* Jika ada banyak variable yang akan di-assign, tanda `=` tidak perlu disejajarkan.

Bad:

```
$okrId       = $request->okrId;
$comment     = $request->comment;
$commentId   = $request->commentId;
$userApprove = $request->userApprove;
$status      = $request->status;

$comment = [
    $okrId       => $request->okrId,
    $comment     => $request->comment,
    $commentId   => $request->commentId,
    $userApprove => $request->userApprove,
    $status      => $request->status,
];
```

Good:

```
$okrId = $request->okrId;
$comment = $request->comment;
$commentId = $request->commentId;
$userApprove = $request->userApprove;
$status = $request->status;

$comment = [
    $okrId => $request->okrId,
    $comment => $request->comment,
    $commentId => $request->commentId,
    $userApprove => $request->userApprove,
    $status => $request->status,
];
```

### Function & Class Method

* Function dan method ditulis secara camelCase, tidak menggunakan c_style.

* Hindari penulisan semua huruf besar.

* Penulisan selalu diawali dengan kata kerja (verb). Penulisan dengan kata benda (noun) dilarang.

* Penulisan kata benda jamak di dalam function atau class method sebaiknya diakhir dengan kata `List` ketimbang menggunakan `s` karena lebih memperjelas `return`.

* Penulisan parameter kedua harus dipisahkan oleh SATU SPASI dari parameter pertama

* Penulisan `{` ditulis di baris yang berbeda. Tidak boleh ditulis di ujung baris.

* Penulisan code di dalam function langsung di bawah `{`. Tidak boleh ada spasi kosong yang memisahkan `{` dan code.

* Penulisan antar-function dipisahkan hanya oleh 1 baris.

Bad:

```
function token($username,$password) {
    // tidak boleh ada baris kosong
    // tanda buka kurawal tidak boleh di ujung baris, tapi di bawah nama function
    // parameter harus dipisahkan oleh satu spasi

    // code
}


function fetchLDAP($username,$password) {
    // code

    // tidak boleh ada baris kosong
}

function gettoken($username,$password) {
    // code
}

function getEmployees()
{
    // code
}

class Login extends Controller
{
    // tidak boleh ada baris kosong

    public function apiGetLogin(Request $request)
    {

        $token = this->token($username,$password);
        // code
    }

    // harus dipisahkan 1 baris kosong

    private function token($username,$password)
    {
        // code
    }

    // tidak boleh ada baris kosong
}
```

Good:

```
function getToken($username, $password)
{
    // code
}

function fetchLdap($username, $password)
{
    // code
}

function getToken($username, $password)
{
    // code
}

function getEmployeeList()
{
    // code
}

class Login extends Controller
{
    public function get(Request $request)
    {
        $token = this->getToken($username, $password);
        // code
    }

    private function getToken($username, $password)
    {
        // code
    }
}
```

### Class

* Penulisan diawali dengan huruf besar dan huruf berikutnya kecil. Jika memiliki lebih dari satu kata, penulisan digabungkan tanpa ada pemisah apapun.

* Penulisan diawali dengan kata benda (noun).

* Hindari penulisan huruf besar semua.

* Tidak boleh menambahkan tulisan `Controller` untuk controller class.

* Untuk View controller, nama class diakhiri dengan `View`.

* Untuk API controller, nama class diakhiri dengan `Api`.

* Penulisan `{` ditulis di baris yang berbeda. Tidak boleh ditulis di ujung baris.

* Class biasanya ditujukan untuk tepat CRUD 1 'resource' dan kumpulan 'resource'. Untuk kumpulan, biasakan menggunakan kata `List` setelah nama resource. Untuk Read 1 resource, dapat diakhiri dengan `Detail` (tidak harus dilakukan).

* Controller class yang digunakan sebagai API hanya boleh memiliki public method dengan nama `get`, `post`, `put`, dan `delete` agar mudah dipahami. Dengan demikian, satu API controller class ditujukan hanya untuk 1 resource dan memudahkan untuk dipahami. Tidak ada masalah jika terdapat banyak file.

* Diperbolehkan untuk memiliki private method yang dipanggil oleh public method.

Good:

```
class OkrView extends Controller
{
    public function get(Request $request)
    {
        return view ('okr.detail');
    }
}

class OkrListApi extends Controller
{
    public function get(Request $request)
    {
        $okrList = Okr::all();

        return response()->json($okrList);
    }
}

class OkrApi extends Controller
{
    public function get(Request $request)
    {
        $okr = Okr::where('id', 1)->get();

        return response()->json($okr);
    }

    public function post(Request $request)
    {
        $firstName = this->getFirstName($request->assignee);

        $okrId = Okr::insertGetId([
            'title' => $request->title,
            'assignee' => $firstName
        ]);

        return response()->json([
            'okrId' => $okrId
        ]);
    }

    public function put(Request $request)
    {
        // code
    }

    public function delete(Request $request)
    {
        // code
    }

    private function getFirstName($assignee)
    {
        return explode(' ', $assignee)[0];
    }
}
```

### Conditional - if else 

* Penulisan `{` ditulis di ujung baris. Tidak boleh ditulis di baris yang berbeda.

* Ada satu spasi pemisah antara `if`, `()`, dan `{`.

* Ada satu spasi pemisah antara variable dan operator.

* Jika menggunakan NOT operator (`!`), tidak ada spasi sebelum dan sesudah `!`.

* Tidak ada spasi setelah `(` dan tidak ada spasi sebelum `)`.

* Tidak ada baris kosong setelah `{` dan tidak ada baris kosong sebelum `}`.

Bad:

```
if( ! $status==0 )
{
    // baris kosong

    // code

    // baris kosong
}
```

Good:

```
if (!$status == 0) {
    // code
}
```

### Conditional - nested if else

* Hindari nested `if`, yaitu `if` di dalam `if` dan seterusnya. Ini susah untuk dipahami developer berikutnya.

* Sebaiknya diubah menjadi beberapa `if`.

* Pikirkan conditional logic pada `if` pertama agar tidak muncul nested if.

* Terkait validasi, `else` dapat dihilangkan dengan memindahkan logic `else` tersebut menjadi `if` di bagian pertama.

Bad:

```
if ($user != NULL) {
    if ($user->age > 30) {
        // code 1
        $result = function1();
    } else {
        // code 2
        $result = function2();
    }
} else {
    // code 3
    $result = function3();
}

return $result;
```

Good:

```
if ($user == NULL) {
    // code 3
    return $result3;
}

if ($user->age > 30) {
    // code 1
    return $result1;
}

return $result2;
```

### Loop: for vs foreach

* Lebih disarankan menggunakan `foreach` karena lebih cepat dipahami ketimbang `for`.

* Di antara `for`/`foreach` dan `(` dipisahkan oleh satu spasi.

* Tidak ada spasi setelah `(` dan tidak ada spasi sebelum `)`.

* Penulisan `{` ditulis di ujung baris. Tidak boleh ditulis di baris yang berbeda.

* Tidak ada baris kosong setelah `{` dan tidak ada baris kosong sebelum `}`.

Bad:

```
foreach( $employees as $employee )
{

    // ada satu baris kosong
    // code
}
```

Good:

```
foreach ($employees as $employee) {
    // code
}
```

### Comment

* Gunakan bahasa yang deskriptif. Jangan menuliskan komentar yang hanya mengulang code.

* Jika menggunakan `//`, ada satu spasi sebagai pemisah.

* Komentar dituliskan di atas code. Tidak ditulis di akhir code dalam keadaan apapun.

* Diperbolehkan menggunakan huruf kecil atau huruf besar di awal kalimat.

* Diperbolehkan menggunakan Bahasa Indonesia, Bahasa Inggris, atau keduanya sekaligus. Lebih baik ada komentar dengan bahasa apapun yang menjelaskan maksud dari code daripada tidak ada komentar.

* Jika kalimat komentar melebihi 80 karakter, ketik pada baris baru.

* Penggunaan `/** ... */` untuk menjelaskan function akan dibahas kemudian.

Bad:

```
//mengecek username dan password
if ($username == NULL && $password == NULL) {
    //code
}

$pi = 3.14; //pi
```

Good:

```
// validasi parameter. untuk memastikan user mengisi semua isian 
// form login
if ($username == NULL && $password == NULL) {
    //code
}

// konstanta untuk menghitung lingkaran
$pi = 3.14;
```

### Import

* Import ditulis secara urut berdasarkan abjad.

Bad:

```
<?php

namespace App\Http\Controllers\Hcm\Views;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;
use App\Models\Hcm\Question;
use App\Models\Hcm\Interact;
use App\Models\Hcm\Role;
use App\Models\User;
use Session;
use Auth;
use Illuminate\Pagination\LengthAwarePaginator;
```

Good:

```
<?php

namespace App\Http\Controllers\Hcm\Views;

use App\Http\Controllers\Controller;
use App\Models\Hcm\Interact;
use App\Models\Hcm\Question;
use App\Models\Hcm\Role;
use App\Models\User;
use Auth;
use Illuminate\Http\Request;
use Illuminate\Pagination\LengthAwarePaginator;
use Session;
```

### Single Responsibility Principle

Class dan method sebaiknya hanya memiliki satu tujuan.

Bad:

```
class EmployeeFetchApi extends Controller
{
    public function get(Request $request)
    {
        $username = $request->username;
        $password = $request->password;
        $nik = $request->nik;

        $employee = Employee::where('nik', $nik)->get();

        // jika tidak ada di database, buat data karyawan baru di database
        if ($employee == NULL) {
            $client = new GuzzleHttp\Client();
            $responseStr = $client->post(
                'https://api.ciheul.com/v1/auth/token',
                [
                    'username' => $username,
                    'password' => $password,
                ]
            );

            $response = json_decode($responseStr->getBody());
            if ($response->status == -1) {
                return NULL;
            }

            $token = $response->data->jwt->token;
            if ($token == NULL) {
                return NULL;
            }

            $responseStr2 = $client->get(
                'https://api.ciheul.com/v1/profile',
                [
                    'header' => [ 'x-authorization' => 'Bearer ' . $token ]
                ]
            );

            $response2 = json_decode($responseStr2->getBody());
            if ($responseStr2->status == -1) {
                return NULL;
            }

            $employee = [
                'nik' => $nik,
                'name' => $response2->name,
                'position' => $response2->position,
                'unit' => $response2->unit,
            ];

            Employee::insert($employee);
        }

        return response()->json([
            'status' => 0,
            'data' => $employee
        ]);
    }
}
```

Good:

```
class EmployeeFetchApi extends Controller
{
    public function get(Request $request)
    {
        $username = $request->username;
        $password = $request->password;
        $nik = $request->nik;

        $employee = Employee::where('nik', $nik)->get();

        // jika tidak ada di database, buat data karyawan baru di database
        if ($employee == NULL) {
            $token = this->getToken($username, $password);
            if ($token == NULL) {
                return NULL;
            }

            $employee = this->fetch($nik, $token);

            Employee::insert($employee);
        }

        return response()->json([
            'status' => 0,
            'data' => $employee
        ]);
    }

    private function fetch($nik, $token)
    {
        $responseStr2 = $client->get(
            'https://api.ciheul.com/v1/profile/' . $nik,
            [
                'header' => [ 'x-authorization' => 'Bearer ' . $token ]
            ]
        );

        $response2 = json_decode($responseStr2->getBody());
        if ($responseStr2->status == -1) {
            return NULL;
        }

        $employee = [
            'nik' => $response2->nik,
            'name' => $response2->name,
            'position' => $response2->position,
            'unit' => $response2->unit,
        ];

        return $employee;
    }

    private function getToken($username, $password)
    {
        $client = new GuzzleHttp\Client();
        $responseStr = $client->post(
            'https://api.ciheul.com/v1/auth/token',
            [
                'username' => $username,
                'password' => $password,
            ]
        );

        $response = json_decode($responseStr->getBody());
        if ($response->status == -1) {
            return NULL;
        }

        $token = $response->data->jwt->token;

        return $token;
    }
}
```