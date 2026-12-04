```dewy
let main = () => {
    lines = p'input'.read_text.trim or_throw .split
    $runtime_assert lines.length >? 0
    size = lines[0].length
    $runtime_assert size =? lines.length
    printl'{size}x{size}'
    grid: array<0|1 length=[size size]> = zeros(size size)
}
```
`zeros` absolutely should let you make any kind of number, not just floats


```dewy
let main = () => {
    lines = p'input'.read_text.trim or_throw .split
    $runtime_assert lines.length >? 0
    size = lines[0].length
    $runtime_assert size =? lines.length
    # printl'{size}x{size}'
    let grid: array<0|1 length=[size size]> = [
        loop _ in 1..size
            loop _ in 1..size
                0
    ]
}
```
trying to generate a 2D grid of zeros, but there's not really a good way to indicate the next dimension. do some thinking about this. technically a strong `zeros` and `ones` capability would help a lot of cases, so maybe not as important, but possibly could still come up. Only thing I can think of is wrapping with `[]` at approprate points (e.g. `[loop _ in 1..size [loop _ in 1..size 0]]`) but the typing is complaining that is a `array<array<int>>` instead of `NDarray<int>`

```dewy
let main = () => {
    lines = p'input'.read_text.trim or_throw .split
    $runtime_assert lines.length >? 0
    size = lines[0].length
    $runtime_assert size =? lines.length
    # printl'{size}x{size}'
    let grid: array<0|1 length=[size size]> = [loop _ in 1..size fill(0 size)]
}
```
this both forced me to add the `let` in front of `grid`, and also was not accepting the type as correct