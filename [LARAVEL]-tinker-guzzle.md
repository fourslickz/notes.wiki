```
$httpClient = new GuzzleHttp\Client(['base_uri' => 'https://x.wablas.com']);
$httpClient->post('/api/send-document', [GuzzleHttp\RequestOptions::HEADERS => ['Accept' => 'application/json', 'Authorization' => 'token'], GuzzleHttp\RequestOptions::FORM_PARAMS => ['phone' => '081*******', 'caption'   => 'invoice', 'document'     => 'https://tes.sgp1.digitaloceanspaces.com/pdf_invoice/RM**********.pdf'], ]);
```

```
$wa = new \App\Services\Whatsapp();
$wa->addRecipient('081336529127'); 
$wa->sendDocument('invoice', 'https://tes.sgp1.digitaloceanspaces.com/pdf_invoice/RM**********.pdf');
```

```
$parameters = ['recipients' => ['081*******'], 'message' => 'test'];
\Queue::push(new App\Jobs\WhatsappMessageSender($parameters)); 
```