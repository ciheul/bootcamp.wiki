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