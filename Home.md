Welcome to the Seg3D wiki!

# Superbuild Dependencies

* Seg3D
  * Python 3.4.3 (Internal copy)
  * Boost (Win32: 1.67, Other: 1.58)
    *   "atomic", "date_time", "exception",  "filesystem",  "regex",  "system", "thread"
  * Boost-Python (Internal copy)
    * Python 3.4.3 (Internal copy)
  * Qt 5.12
  * Zlib (Internal/master)
  * Glew (Internal/master)
  * Freetype (Internal/master)
  * SQLite (Internal/master)
  * LibPNG (Internal/master)
  * Teem  1.11 (SCI/master)
  * ITK (**points to official master. Please change to 5.2 tag**)
  * Tetgen 1.4.3
  * Eigen (deprecated official mirror/3.3.7)--only used in ImplicitModel--move?
  * ImplicitFunction (our code)
    * Tetgen
