# nesstarR 0.2.0

* `nesstar_read_dataset()` has `skip` and `n_max` arguments to read a block of rows. This allowsa large dataset to be read in parts with less memory.

* Reads older Nesstar files (NSS 52nd round): numeric columns marked as text, and padded
  column regions with a wrong declared width, now decode correctly.

* `nesstar_variables()` has `type`, `stored_width` and `layout` columns.

* `nesstar_export()` now first writes to a `.part` file and renames it when done

# nesstarR 0.1.0

* Initial CRAN submission.
