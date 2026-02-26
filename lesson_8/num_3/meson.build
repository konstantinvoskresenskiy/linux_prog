project('linux_prog', 'cpp',
  version : '1.0.0',
  default_options : ['warning_level=3', 'cpp_std=c++11'])

# Поиск библиотеки zlib через pkg-config
zlib_dep = dependency('zlib', required : true)

# Исполняемый файл
executable('program',
           'main.cc',
           dependencies : zlib_dep,
           install : true)
