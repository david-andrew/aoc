
```dewy
targets = r.split','.map(x=>int(x))
$runtime_assert all(targets .is? int)
```
I believe `is?` definitely should support being vectorized.
Also it was complaining about me using `int` directly (or `@int` (which probably is the more correct spelling)) for the map function so I had to make the lambda (`x=>int(x)`). you absolutely should be able to pass int as a callable directly.


```dewy
links:dict<id set<id>> = ...
loop source, targets in links {}
```
it's complaining about the dict item unpack syntax here. you absolutely should be able to use commas (which are sugar for wrapping in `()`) to get the two values from iterating over the dict pairs. i.e. these are all equivalent: `loop source, target in links ...`, `loop (source target) in links ...`, `loop (source, target) in links ...`, `loop [source target] in links ...`, `loop {source target} in links ...`, etc.




```dewy
    start = loop (source targets) in links {
        if targets.length =? 2 { 
            printl'{source}->{targets}'
            source
            break
        }
    }
```
taking a stab at searching for a single value from within a loop. not 100% sure this is how dewy should support it, though perhaps yes. basically the loop can only express up to 1 values, so it seems reasonable to allow saving that value to a variable. the one tricky thing I'm not sure of is when no result was found. that means the loop expressed void, which I'm not sure something like `or_throw` ought to work with. but basically that's what I'd want is to be able to or_throw if the whole expression didn't find whatever I was looking for.



```dewy
id:type = int<(>?0)>


str2id = (s:string):>id|error => {
    i = int(s) or_throw
    if i not >? 0 return error'invalid value for id: {i}'
    i
}

main = () => {
    links:dict<id set<id>> = []
    lines = p'input'.read_text.trim.split'\n' or_throw
    loop line in lines {   # I do appreciate how you can't iterate over something with error's as alternatives. it's a nice break point to make you go back and handle errors of things you've loaded
        parts = line.split'-'
        $runtime_assert parts.length =? 2
        (l r) = parts
        node = str2id(l) or_throw
        if node not in? links links[node] = []
        loop target_str in r.trim.split',' {
            target = str2id(target_str) or_throw
            links[node].push(target)
            if target not in? links links[target] = []
            links[target].push(node)
        }
    }
    start:id|none = none
    loop (source targets) in links {
        if targets.length =? 2 { 
            # printl'{source}->{targets}'
            start = source
            break
        }
    }
    if start is? none return error"no corners found in input"

    frontier:array<id> = [start]
    visited:set<id> = []
    loop frontier.length >? 0 {
        cur = frontier.pop
        visited.push(cur)
        targets = links[cur]
    }



}
```
I'm wondering if there's a straightforward way to make it clear the all of the IDs I'm ever working with are members of `link`? because I know I'm only working with IDs from within `link`, so it's a pain in the butt if I have to check membership before `targets = links[cur]`



```dewy
targets:set<id length=2>|none=none 
```
didn't let me declare a set with a specific length



```dewy
    # get next until width//2
    loop _ in 0..width//2 {
        $runtime_assert cur in? links
        cur_targets = links[cur]
        next2:array<id> = []
        loop cur_target in cur_targets if cur_target not in? visited next2.push(cur_target)
        $runtime_assert next2.length =? 2
        $runtime_assert next2[0] in? links and next2[1] in? links
        intersect = links[next2[0]] & links[next2[1]]
        $runtime_assert intersect.length =? 2
        a = intersect.pop
        if a =? cur a = intersect.pop
    }
```
complaining that the second `intersect.pop` might not be non-empty even though I just checked that the length was exactly 2...



```dewy
visited.push.(next2)
```
this didn't want to let me do a vectorized call of push (i.e. push 2 values at a time)

-------------------------------------------------------------------------------------






```dewy
id:type = int<(>?0)>
links:dict<id id>
lines = p'input'.read_text.trim.split'\n' or_throw
loop line in lines {
    $runtime_assert '-' in? line
    l,r = line.split'-'  # this is complaining about the sy
}
```

`l,r = line.split'-'`  is complaining about the syntax. also technically doing `(l,r) = ...` should be allowed too since commas are just sugar for wrapping in parens (i.e. `(l,r)` = `((l r))`), and the extra parenthesis don't have any affect on the unpack


```dewy
 (l r) = line.split'-'  
```
I want an inline way to do $runtime_assert/or_throw/something to check and guarantee that the number of elements is 2 otherwise bail out. probably do a design round, but something like:
```dewy
line.split'-' check_or_throw .length >? 2
```
though I'm not really satisfied, I think there could be a pretty compelling construction that plays to dewy's strengths. perhaps it could be done with lambdas:
```dewy
line.split'-' (.length >? 2)
```
though that seems like not quite yet supported dewy. though tangentially, I wonder if we should consider supporting such kinds of constructions of lambdas (i.e. able to combine the binary expression missing one of its operands with other operators `(.length >? 2)`)

I think technically this is an already working version of it?:
```dewy
(lines.split'-' $runtime_assert ...what goes here... >? 2)
```
though actually no it wouldn't work because you need a way to compare on the value and then also pass it along... mostly I was thinking about how I had this `[loop x >? 0 (x%base x//=base)]` where I'm expressing a value and then doing something after expressing the value. but this doesn't really do the right thing for what I'm describing above


also I'm realizing a lot of time I do $runtime_assert, but actually I probably want something that is sort of like check some condition or throw. It doesn't matter for the current advent of code stuff I'm making which usually is just a quick run off run and validating the input or crashing, but I can forsee in larger codebases, it probably would be useful to have a quick way to do that kind of check or throw

```dewy
    parts = line.split'-'
    $runtime_assert parts.length =? 2
    (l r) = parts
    l = int(l) or_throw
```
I want to be able to like redeclare or change the type of something. so first l starts as a string, but then I refine it into an int, but it doesn't want to respect changing the type. This is actually a pretty big annoyance I have with some languages, frequently I'm done with some old version/type of a thing and want to replace it with a more processed/refined version withouth having to come up with a new name. dewy absolutely should support this

Annotating the `(l:int|string r) = parts` then complained on the next line that int|string couldn't be converted to int. setting aside whether or not `int` takes only strings or can take ints as well, just the whole tracking of what type things are here is really bugging me. we literally see, l starts as a string, and then I want to switch it over to an int. I don't think it really should be soo difficult


```dewy
    parts = line.split'-'
    $runtime_assert parts.length =? 2
    (l r) = parts
    node = int(l) or_throw
    targets = r.split','.map(@int)
```
complaining that there exists no map function on `array<string>`



# also for this problem, it might be nice if there's a convenient string parsing approach
# e.g. the format here is <id>-<id>(,<id>)*
# I think dewy needs to have excellent parsing capabilities that blow the ergonomics of current regex/parsing out of the water
# 