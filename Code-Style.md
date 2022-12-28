We employ Clang-Format in this project,
and the format is defined in [`.clang-format`](https://github.com/mmcesim/mmcesim/blob/master/.clang-format).

## Procedure
You can use our shell script
```
./misc/format
```
to automatically apply Clang-Format under the project root.
On a Unix/Linux system, you may need
```sh
chmod +x ./misc/format
```
to grant it execution permission.

If you do not want Clang-Format in a region of code,
you need to use `// clang-format off` and `// clang-format off` to wrap that.
For example,
```cpp
// clang-format off
while (true) {
    /* Here are code you do not want Clang-Format applied. */
    std::cout << "Do not touch my code here!" << std::endl;
}
// clang-format on
```
But you do need a fair reason for not using Clang-Format.
The exception includes the `Alg::write` function in
[`src/export/alg.cpp`](https://github.com/mmcesim/mmcesim/blob/master/src/export/alg.cpp)
which involves a heavy amount of macros that Clang-Format fails to understand.

## Fall Back
If you fail to comply with the Clang-Format requirement,
a [GitHub CI](https://github.com/mmcesim/mmcesim/actions/workflows/format.yml)
by [@mmcesim-bot](https://github.com/mmcesim-bot) will automatically do that for you.

> However, it is advised to run `./misc/format` before you committing.
