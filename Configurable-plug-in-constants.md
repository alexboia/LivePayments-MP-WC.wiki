Constants are defined in [`lvdwcmc-plugin-header.php`](https://github.com/alexboia/LivePayments-MP-WC/blob/master/lvdwcmc-plugin-header.php) and the following can be overridden in `wp-config.php`.

| Constant | Type | Description |
| --- | --- | --- |
| `LVD_WCMC_PAYMENT_ASSET_UPLOAD_CHUNK_SIZE` | `int` | The chunk size is the maxim file chunk, expressed in bytes, that can be uploaded in one sitting. If a file is larger than this size, it will be split in multiple chunks, which will be uploaded in sequence. |
| `LVD_WCMC_PAYMENT_ASSET_UPLOAD_MAX_FILE_SIZE` | `int` | The maximum size, in bytes, the the plug-in allows for the track file. That is, track files larger than this are rejected.  Defaults to 10485760 or `wp_max_upload_size()`, whichever is larger. |
| `LVD_WCMC_RECORDS_PER_PAGE` | `int` | The number of records per page displayed by LivePayments-MP-WC in listings that it manages (such as payment transactions listing). |