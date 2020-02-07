**Sorting daftar isi (Array Multidimensional) berdasarkan numbering (tipe string) menggunakan SORT_NATURAL**

```
$headings = Heading::join('sequence',
                          'heading.id', '=', 'sequence.heading_id')
                   ->select('heading.text',
                            'sequence.numbering',
                            'sequence.is_kpi')
                   ->where('sequence.year', $request->year)
                   ->get();

// extract informasi numbering ke dalam array baru untuk array_multisort
$keys = $headings->map(function ($item) {
    return $item->numbering;
});

$headings = $headings->toArray();

// sorting $headings secara sort natural (human way) berdasarkan
// array yang berisi numbering (hasil extract dari $headings)
array_multisort($keys->toArray(), SORT_NATURAL, $headings);
```