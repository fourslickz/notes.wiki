```
            $member_update->get()->chunk(1000)->each(function($chunk){
                $chunk->each(function($item){
                    $item->update([
                        'status' => false,
                    ]);
                });
            });
```