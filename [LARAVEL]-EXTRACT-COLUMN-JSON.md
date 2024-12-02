$kegiatan = tmx_kegiatan::where('giat_id', 1371)->get();

foreach ($kegiatan as $item) { \
    $nama = $item->nama; \
    $formulirData = json_decode($item->formulir, true); \

    $nomorWhatsapp = collect($formulirData)->firstWhere('title', 'Nomor Whatsapp'); \

    echo "Nama: " . $nama . "\n"; \
    echo "Nomor Whatsapp: " . ($nomorWhatsapp['value'] ?? 'Not Available') . "\n"; \
}
``

