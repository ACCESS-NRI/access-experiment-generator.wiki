## Some notes on the yaml format

### Quotes 
In the yaml input, strings can often be written without quotes. However, quotes are needed when the string contains special characters or might be misinterpreted by the parser. 

Use quotes if:

- The string starts with special characters (:, -, ?, #, *, &, %, @, !).
- The string contains a colon (`:`) followed by a space (YAML would think it’s a key–value separator).
- The string is coincident with magic keywords, such as (yes, no, true, false, on, off, null, ~)
- You want to include newlines or preserve leading/trailing spaces.
- The string contains newlines or escape sequences: Use double quotes for \n, \t, etc.


Some examples could be
```yaml
a: -item # yaml treats -item as a list
b: "-item" # this is correct
```

```yaml
a: 12:34 pm # yaml thinks ":" starts a new mapping
b: "12:34 pm" # this is correct
```

```yaml
a: "hello\nworld" # this preserves new lines
b: "  hello world  " # this preserves spacings
```

```yaml
# coincident with magic keywords
a: yes # yaml interpretes this as True
b: no # yaml interpretes this as False
c: null # None
d: ~ # None
...
```

### Collections
- Lists (sequences): Use `-` for each item
- Dictionaries (mappings): Use `key: value` pairs

#### Simple examples
```
# Simple list
A:
  - a1
  - a2

# Simple dict
A:
  a1: b
  a2: c
```

#### nested examples
```
# Dict contains a list
A:
  B: b1
  C:
    - c1
    - c2
    - c3

# List of dicts
A:
  - B: b1
    C:
      D: d1
      E: e1
  - B: b2
    C:
      D: d2
      E: e2

# dict contains a list of dicts
A:
  B:
    - D: d1
      E: e1
    - D: d2
      E: e2

# list of lists
A:
  - - B
    - C # [[B,C]]
  - - B # [[B]]

```


## How values are selected per experiment?
### Example case:
Assume we have three perturbation experiments - `expt1`, `expt2`, and `expt3` with corresponding indices, `index = 0,1,2`

### 1. Scalar (numbers/strings)
- A plain scalar is broadcast to all three experiments.
```yaml
# yaml
a: 1
b: x

# python
data = {"a": 1, b: "x"}
```
- Result:

    - `a=1, b="x"` (same for all three)

### 2. Nested dict
- Dicts are processed recursively.
- Each nested value follows the same rules as if it were top-level.
```yaml
# yaml
outer:
  a: 10
  b: [1, 2, 3]

# python
data = {"outer": {"a": 10, "b": [1, 2, 3]}}
```
- Result:

    - index 0 -> outer = {"a": 10, "b": 1}

    - index 1 -> outer = {"a": 10, "b": 2}

    - index 2 -> outer = {"a": 10, "b": 3}


### 3. Plain lists
- Broadcast:
   - If the list has one element, broadcast that element to all indices.
   - It it has >1 element but they are all identical, broadcast the first element. (TODO: remove this)

- Indexing：
   - Otherwise, the list length must equal the number of total experiments, and take value[index].

- Filtering of selected element(s):
   - If the selected element is None, "REMOVE", or `~`, it's treated as absent -> None is returned, which means `remove this key`.

#### 3.1 single-element list
```yaml
# yaml
a: [1]
b: [x]

# python
data = {"a": [1], "b": ["x"]}
```
- Result
    - a = 1, b = "x" (same for all).

#### 3.2 identical multi-element list -> broadcast first
```yaml
# yaml
a: [5, 5, 5]

# python
data = {"a": [5, 5, 5]}
```
- Result
    - a = 5 for all indices.

#### 3.3 length equals `total_exps` -> pick by index
```yaml
# yaml
queue: [normal, express, normalbw]

#python
data = {"queue": ["normal", "express", "normalbw"]}

- Results:

    - idx 0 -> queue = "normal"

    - idx 1 -> queue = "express"

    - idx 2 -> queue = "normalbw"

#### 3.4 length mismatch -> error
```yaml
# yaml
cpl_dt: [1800, 1200]
```
This will raises ValueError: inner list length must be 1, identical, or exactly `total_exps`.

#### 3.5 filtering a selected scalar
```yaml
flag: [true, ~, true]
```
- Result
    - idx 0 -> flag = true

    - idx 1 -> flag = None (selected ~)

    - idx 2 -> flag = true

### Lists of lists
- broadcast a single row
- per-index row selection
- filtering within the selected row
- Error if length mismatch

#### 4.1 broadcast one inner list to all
```yaml
# yaml
modules:
  load:
    - - access-om3
```
- Result
    - modules.load = ["access-om3"] (same for all)

#### 4.2 per-index pick with filtering
```yaml
# yaml
modules:
  load:
    - [A] # index 0
    - [~] # index 1 -> filtered to empty → becomes None
    - [A, REMOVE] # index 2 -> filtered to ["A"]
```

- Results:

    - idx 0 -> modules.load = ["A"]

    - idx 1 -> modules.load = None (key should be removed)

    - idx 2 -> modules.load = ["A"]

#### 4.3 error on wrong outer length
```yaml
# yaml (outer_len = 2 but total_exps = 3)
modules:
  load:
    - - A
    - - B
```
This raises ValueError (outer list-of-lists must have length 1 or total_exps).
