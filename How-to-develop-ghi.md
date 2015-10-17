# How to develop ghi

Developing `ghi` is quite straightforward thanks to [mrake](https://github.com/ruby/rake), a make-like build utility for Ruby.

1. Checkout this repo

    ```
    git clone https://github.com/stephencelis/ghi.git
    ```

2. Change into the directory and run the build command

    ```
    cd ghi/
    rake build
    ```

`rake build` grabs all of the files inside the [`lib/`](https://github.com/stephencelis/ghi/tree/master/lib) and [`bin/`](https://github.com/stephencelis/ghi/tree/master/bin) directories and merges them together into the [standalone script](https://github.com/stephencelis/ghi/blob/master/ghi)