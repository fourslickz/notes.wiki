```
<?php

namespace App\Helpers;

class ParseHelper {
    public static function name($name, $greedy=false)
    {
        return self::clearTitle('', '. ', $name) ?? self::clearTitle('. ', ', ', $name);
    }

    private static function clearTitle($firstMatch, $lastMatch, $name, $greedy=false)
    {

        $start = preg_quote($firstMatch, '/');
        $end   = preg_quote($lastMatch, '/');
     
        $format = '/(%s)(.*';
        if (!$greedy) $format .= '?';
        $format .= ')(%s)/';
     
        $pattern = sprintf($format, $start, $end);
        preg_match($pattern, $name, $matches);

        return $matches[2] ?? null;
    }
}
```