```
$httpClient = new GuzzleHttp\Client(['base_uri' => 'https://x.wablas.com']);
$httpClient->post('/api/send-document', [GuzzleHttp\RequestOptions::HEADERS => ['Accept' => 'application/json', 'Authorization' => 'token'], GuzzleHttp\RequestOptions::FORM_PARAMS => ['phone' => '081336529127', 'caption'   => 'invoice', 'document'     => 'https://tes.sgp1.digitaloceanspaces.com/pdf_invoice/RM291995638141.pdf'], ]);
```