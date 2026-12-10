# game-tree

Game trees for extensive-form games in list notation — Typst + fletcher

[日本語](readme.md) | **English**

**User Manual**

> **Overview.** Write a tree in Typst markup using bullet (`-`) and numbered (`+`) list items, and it is drawn as the game tree of an extensive-form game. Besides decision nodes, payoffs, branch labels, and information sets, it supports what you need to explain backward induction — equilibrium-path highlighting, propagated values, pruning, and subgame boxes — as well as per-node shapes for chance moves and the like. The orientation can be switched between vertical and horizontal. In the classic Selten's horse, the information set spans different depths of the tree, so a dedicated function with hand-placed coordinates, `selten-horse`, is provided separately. The extensive form of a signaling game (the "crab diagram") is also provided as `signaling-game`.

## Contents

1. [Setup](#1-setup)
2. [Basic notation](#2-basic-notation)
3. [Orientation and size](#3-orientation-and-size)
4. [Node rendering (`node-render`)](#4-node-rendering-node-render)
5. [Branch label position (`#side`)](#5-branch-label-position-side)
6. [Information sets (`#info`)](#6-information-sets-info)
7. [Backward induction kit](#7-backward-induction-kit)
8. [Subgames (`#subgame`)](#8-subgames-subgame)
9. [Per-node attributes and shapes (`#mark`)](#9-per-node-attributes-and-shapes-mark)
10. [Continuous actions (fan) (`#cont`)](#10-continuous-actions-fan-cont)
11. [Marker quick reference](#11-marker-quick-reference)
12. [`game-tree` parameter quick reference](#12-game-tree-parameter-quick-reference)
13. [`selten-horse`](#13-selten-horse)
14. [`signaling-game`](#14-signaling-game)
15. [Gallery](#15-gallery)
16. [Notes and limitations](#16-notes-and-limitations)

---

## 1. Setup

Put the `.typ` files in the same directory and import the functions you need.

```typst
#import "game-tree.typ": game-tree, info, side, name, val, pick, dim, subgame, mark, cont
#import "selten-horse.typ": selten-horse
#import "signaling-game.typ": signaling-game
```

The only dependency is `fletcher` (which uses `cetz` internally); in a normal Typst environment it is downloaded automatically on the first compile. If your figures contain Japanese text, specify a CJK font (e.g. Noto Serif CJK JP) with `#set text(font: ...)`.

## 2. Basic notation

An item starting with `-` is a **node** (the name of the player to move, or the payoffs at a terminal node), and a `+` item indented directly beneath it is the **label of the branch** leading to the child that follows. The `-` right after a `+` is that branch's destination (the child node). If you omit (or comment out) the `+`, the branch has no label.

```typst
#game-tree[
- $1$
  + $L$
  - $2$
    + $ell$
    - $(3,1)$
//    + $r$   ← commented out: no label
    - $(0,0)$
  + $R$
  - $(1,1)$
]
```

A node's body can be any content (math `$...$`, text, images, etc.). A single root is assumed: the first top-level `-` item is treated as the root.

## 3. Orientation and size

Choose the orientation with `dir` (`"down"`: vertical, root at the top / `"up"` / `"right"`: horizontal, root on the left / `"left"`). `level-sep` is the spacing between levels, and `sibling-sep` is the spacing between siblings.

```typst
#game-tree(dir: "right", level-sep: 14mm, sibling-sep: 12mm)[
- $1$
  + $L$
  - $2$
    + $ell$
    - $(3,1)$
    + $r$
    - $(0,0)$
  + $R$
  - $(1,1)$
]
```

## 4. Node rendering (`node-render`)

`node-render` is a hook that receives each node's record `n` and returns the content to draw. The default is `n => n.body` (show the body as is). The fields of `n` are as follows.

| Field | Contents |
|---|---|
| `n.body` | The node's displayed content (what you wrote after `-`) |
| `n.leaf` | `true` for a leaf (terminal node) |
| `n.dimmed` | `true` if the node is dimmed (`#dim` and its propagation) |
| `n.nm` | The content of `#name(...)`, or `none` |
| `n.val` | The content of `#val(...)`, or `none` |
| `n.sub` | `true` if marked with `#subgame` |
| `n.iset` | The tag of `#info(...)`, or `none` |
| `n.mark` | The dictionary given via `#mark(...)` (default `(:)`) |
| `n.pos` | Coordinates `(col, row)` in fletcher |
| `n.id`, `n.x` | Internal ID / logical spread coordinate |

For example, a renderer that circles decision nodes and changes the outline color when dimmed can be written as follows (this manual defines it as `circled` and uses it in the examples below).

```typst
#let circled(n) = if n.leaf { n.body } else {
  box(circle(radius: 9pt, inset: 0pt,
    stroke: if n.dimmed { 0.6pt + gray } else { 0.6pt })[
    #align(center + horizon)[#n.body]])
}
#game-tree(node-render: circled)[
- $1$
  + $L$
  - $2$
    + $ell$
    - $(3,1)$
    + $r$
    - $(0,0)$
  + $R$
  - $(1,1)$
]
```

## 5. Branch label position (`#side`)

Adding `#side("...")` to a branch line (`+`) sets that branch's label position in screen terms. When a horizontal layout looks unbalanced, you can send labels above or below branch by branch. The table below shows how each value maps to each orientation ("–" means the value is invalid because it would lie along the branch; the label falls back to the default position).

| dir | `"above"` | `"below"` | `"left"` | `"right"` | `"on"` |
|---|:-:|:-:|:-:|:-:|:-:|
| `down`/`up` | – | – | left | right | on the branch |
| `right`/`left` | above | below | – | – | on the branch |

```typst
#game-tree(dir: "right")[
- $1$
  + $L$ #side("above")
  - $2$
    + $ell$ #side("above")
    - $(3,1)$
    + $r$ #side("below")
    - $(0,0)$
  + $R$ #side("below")
  - $(1,1)$
]
```

The default side for all branches can also be set with the function argument `label-side` (e.g. `label-side: "above"`); a `#side` on an individual branch overrides it.

## 6. Information sets (`#info`)

Adding `#info("tag")` to a node line connects the nodes that share the same tag with a dashed line (the standard way to show that the player cannot tell them apart). Three or more nodes are connected in a chain.

```typst
#game-tree(node-render: circled)[
- $1$
  + $L$
  - $2$ #info("a")
    + $ell$
    - $(3,1)$
    + $r$
    - $(0,0)$
  + $R$
  - $2$ #info("a")
    + $ell$
    - $(2,2)$
    + $r$
    - $(1,4)$
]
```

The dashed line's appearance can be changed with `iset-stroke`. Note that when an information set spans different depths of the tree (as in Selten's horse), the automatic layout cannot put its nodes on the same level; use `selten-horse` (described below) or hand-placed coordinates instead.

## 7. Backward induction kit

Three markers for explaining backward induction.

| Marker | Line | Effect |
|---|:-:|---|
| `#pick` | `+` | Highlights the branch as part of the equilibrium path (thick, colored line: `pick-stroke`) |
| `#val(c)` | `-` | Shows the value determined by backward induction below the node |
| `#dim` | `+` / `-` | Dims. On a branch, **the whole subtree** turns gray (pruning) |

An entry deterrence game. The SPE is (In, Accommodate). `In` and `Acc` are highlighted, the `Fight` branch is pruned, and each node carries a reference name and a propagated value. `node-render` also checks `n.dimmed` to change the outline color when dimmed.

```typst
#game-tree(
  node-render: circled,
  level-sep: 20mm, sibling-sep: 22mm,
)[
- $1$ #name($x_0$) #val($(2,1)$)
  + In #pick
  - $2$ #name($x_1$) #val($(2,1)$)
    + Fight #dim
    - $(-1,-1)$
    + Acc #pick
    - $(2,1)$
  + Out
  - $(0,2)$
]
```

Colors and positions can be adjusted with `pick-stroke`, `val-fill` / `val-gap`, and `dim-fill` / `dim-stroke`.

## 8. Subgames (`#subgame`)

Adding `#subgame` to a node line draws a box around its entire subtree (using fletcher's `enclose`).

```typst
#game-tree(node-render: circled, sibling-sep: 20mm)[
- $1$
  + In #pick
  - $2$ #subgame
    + Fight #dim
    - $(-1,-1)$
    + Acc #pick
    - $(2,1)$
  + Out
  - $(0,2)$
]
```

The box's appearance is controlled by `subgame-stroke` / `subgame-radius` / `subgame-inset` / `subgame-fill`.

## 9. Per-node attributes and shapes (`#mark`)

`#mark(key: value, ...)` attaches arbitrary attributes to a node, and `node-render` can look at `n.mark` to draw nodes differently. Here is an example that draws a chance move (Nature) as a square (probabilities are simply written as branch labels).

```typst
#let withsquare(n) = {
  if n.leaf { n.body }
  else if n.mark.at("shape", default: "circle") == "square" {
    box(rect(stroke: 0.6pt, inset: 4pt, n.body))
  } else { circled(n) }
}
#game-tree(node-render: withsquare)[
- $1$
  + In
  - $N$ #mark(shape: "square")
    + $1\/2$
    - $(1,1)$
    + $1\/2$
    - $(0,0)$
  + Out
  - $(2,2)$
]
```

## 10. Continuous actions (fan) (`#cont`)

A continuous action set (price, quantity, effort, etc.) is drawn as a **fan** by adding `#cont(action-label, ...)` to a node line. The fan is a circular sector centered on the decision node (with the arc facing away from the node), from which a single branch representing a typical choice extends.

With one child it is a **continuation** (the representative branch leads to that successor node); with no children it is **terminal** (the representative branch leads to a payoff, given by `payoff:`).

```typst
// Continuation: player 1 chooses a continuous q; player 2 observes it and responds with H/L
#game-tree(node-render: circled, level-sep: 18mm)[
- $1$ #cont($q$)
  - $2$
    + $H$
    - $(3,1)$
    + $L$
    - $(1,2)$
]
```

```typst
// Terminal: continuous action → a continuum of payoffs. Bound labels via lo:/hi:
#game-tree(node-render: circled, level-sep: 18mm)[
- $1$ #cont($q$, payoff: $u_1(q)$, lo: $0$, hi: $infinity$)
]
```

The options of `#cont` are `payoff` (terminal payoff), `theta` (opening angle), `r` (radius), `d` (distance to the payoff in the terminal case), and `lo`/`hi` (labels at the two ends). Global defaults are set by the function arguments `cont-theta` / `cont-r` / `cont-d`, and the strokes by `cont-sector-stroke` (fan) / `cont-branch-stroke` (representative branch). The fan is a true circular arc only when `level-sep` and `sibling-sep` are roughly equal (they are equal by default).

## 11. Marker quick reference

| Marker | Line | Effect |
|---|:-:|---|
| `#name(c)` | `-` | Shows a reference name in small type above the node |
| `#val(c)` | `-` | Shows a propagated value below the node |
| `#dim` | `-` / `+` | Dims (on a branch, propagates to the subtree) |
| `#subgame` | `-` | Draws a box around the subtree |
| `#mark(k: v)` | `-` | Stores arbitrary attributes in `n.mark` |
| `#info("t")` | `-` | Connects nodes with the same tag by a dashed line (information set) |
| `#side("...")` | `+` | Label position (in screen terms) |
| `#pick` | `+` | Highlights the branch as part of the equilibrium path |
| `#cont(a, ..)` | `-` | Fan for continuous actions + representative branch (one child = continuation / no child = terminal) |

Several markers can be combined on one line (e.g. `- $2$ #name($x_1$) #val($(2,1)$) #subgame`).

## 12. `game-tree` parameter quick reference

| Argument | Default | Meaning |
|---|---|---|
| `dir` | `"down"` | Orientation: down/up/right/left |
| `level-sep` | `16mm` | Spacing between levels |
| `sibling-sep` | `16mm` | Spacing between siblings |
| `node-render` | `n => n.body` | Node rendering function |
| `edge-marks` | `"-"` | Branch arrow marks (`none` for a plain line) |
| `edge-stroke` | `0.7pt` | Branch stroke |
| `label-pos` | `0.5` | Branch label position (0–1) |
| `label-sep` | `2pt` | Distance between branch and label |
| `label-side` | `none` | Default side for all branches (in screen terms) |
| `name-gap` / `-size` / `-fill` | `1.1em` / `0.8em` / `gray` | Position, size, and color of `#name` |
| `val-gap` / `-size` / `-fill` | `0.9em` / `0.85em` / (teal) | Position, size, and color of `#val` |
| `pick-stroke` | (1.7pt, blue) | Highlight stroke for `#pick` |
| `dim-fill` / `dim-stroke` | (gray) | Text color / stroke for `#dim` |
| `subgame-stroke` | (gray, dashed) | Frame stroke for `#subgame` |
| `subgame-radius` / `-inset` / `-fill` | `3pt` / `7pt` / `none` | Corner radius, padding, and fill of the frame |
| `iset-stroke` | (0.6pt, dashed) | Dashed line for information sets |
| `cont-theta` / `cont-r` / `cont-d` | `38deg` / `0.7` / `1.15` | Fan opening angle / radius / terminal distance |
| `cont-sector-stroke` / `cont-branch-stroke` | (gray) / `0.8pt` | Fan stroke / representative-branch stroke |

Any other arguments (except `spacing`) are passed straight through to the internal `diagram`.

## 13. `selten-horse`

A dedicated generator for Selten's horse that uses hand-placed coordinates. Because the information set spans different depths of the tree, the two player-3 nodes are placed at the same height to produce the standard figure.

```typst
#selten-horse()
```

The structure: player 1 chooses $C$/$D$; after $C$, player 2 chooses $c$/$d$; player 1's $D$ and player 2's $c$ lead to the two nodes of player 3's information set, where player 3 chooses $L$/$R$. An example with the labels, payoffs, and orientation replaced:

```typst
#selten-horse(
  dir: "down",
  a-C: $C$, a-D: $D$, b-c: $c$, b-d: $d$, c-L: $ell$, c-R: $r$,
  pay-DL: $(1,1,1)$, pay-DR: $(3,3,0)$,
  pay-d: $(2,2,2)$, pay-cL: $(0,0,0)$, pay-cR: $(4,4,1)$,
)
```

| Argument | Default | Meaning |
|---|---|---|
| `a-C` / `a-D` | `$C$` / `$D$` | Player 1's action labels |
| `b-c` / `b-d` | `$c$` / `$d$` | Player 2's action labels |
| `c-L` / `c-R` | `$L$` / `$R$` | Player 3's action labels |
| `pay-DL` `pay-DR` | `$(1,1,1)$` `$(3,3,0)$` | Payoffs after 1:D when 3 plays L / R |
| `pay-d` | `$(0,0,0)$` | Payoffs after 2:d |
| `pay-cL` `pay-cR` | `$(4,4,0)$` `$(2,2,2)$` | Payoffs after 1:C, 2:c when 3 plays L / R |
| `p1` / `p2` / `p3` | `$1$` / `$2$` / `$3$` | Names shown in the decision nodes |
| `dir` | `"down"` | Orientation |
| `level-sep` / `sibling-sep` | `16mm` / `14mm` | Spacing |
| `node-radius` | `7pt` | Radius of the decision-node circles |
| `edge-stroke` / `iset-stroke` | `0.7pt` / (dashed) | Branch / information-set stroke |

The default payoffs are just an example.

## 14. `signaling-game`

A dedicated generator that draws the extensive form of a signaling game (nicknamed the "crab diagram" in Japanese): 2 types × 2 messages × 2 actions. Nature, at the center, chooses the type; the sender (1) observes it and sends a message; the receiver (2) cannot observe the type, so for each message the receiver's nodes are connected by a dashed line into an information set (left = `msg-1`, right = `msg-2`).

```typst
#signaling-game()
```

An example with the labels, probabilities, and payoffs replaced (in the style of job-market signaling; S = student, F = firm):

```typst
#signaling-game(
  sender:[S],
  receiver:[F],
  nature:[Nature],
  nat-1: [High ability $(p)$], nat-2: [Low ability $(1-p)$],
  msg-1: [College], msg-2: [No college],
  act-1: [Hire], act-2: [Reject],
)
```

| Argument | Default | Meaning |
|---|---|---|
| `sender` / `receiver` | `$1$` / `$2$` | Names of the sender / receiver |
| `nature` | (black dot) | Appearance of the chance node |
| `nat-1` / `nat-2` | `$t_1(p)$` / `$t_2(1-p)$` | Nature's branches (type and probability) |
| `msg-1` / `msg-2` | `$m_1$` / `$m_2$` | Message labels |
| `act-1` / `act-2` | `$a$` / `$b$` | Receiver's action labels |
| `pay-11a` … `pay-22b` | (example values) | The 8 terminal payoffs (sender, receiver). |
| `vtype` / `arm` / `claw` / `claw-spread` | `2.0` / `3.2` / `1.8` / `0.8` | Layout distances |
| `node-radius` / `spacing` | `8pt` / `(10mm,10mm)` | Node radius / spacing |
| `edge-stroke` / `iset-stroke` | `0.7pt` / (dashed) | Branch / information-set stroke |

## 15. Gallery

Examples that combine several features.

### Three-stage game with alternating moves (path highlighting + values)

```typst
#game-tree(node-render: circled, sibling-sep: 14mm, level-sep: 16mm)[
- $1$ #name($x_0$) #val($(3,2)$)
  + $T$ #pick
  - $2$ #name($x_1$) #val($(3,2)$)
    + $ell$ #pick
    - $3$ #val($(3,2)$)
      + $u$ #pick
      - $(3,2)$
      + $d$ #dim
      - $(0,0)$
    + $r$ #dim
    - $(1,1)$
  + $B$ #dim
  - $(2,3)$
]
```

### Simultaneous moves with an information set (subgame box)

```typst
#game-tree(node-render: circled, sibling-sep: 18mm)[
- $1$ #subgame
  + $A$
  - $2$ #info("h")
    + $L$
    - $(2,2)$
    + $R$
    - $(0,3)$
  + $B$
  - $2$ #info("h")
    + $L$
    - $(3,0)$
    + $R$
    - $(1,1)$
]
```

### Two-stage game with continuous actions (Stackelberg type)

```typst
#game-tree(node-render: circled, level-sep: 20mm, sibling-sep: 18mm)[
- $1$ #cont($q_1$)
  - $2$ #cont($q_2$, payoff: $(pi_1, pi_2)$)
]
```

## 16. Notes and limitations

- Only a single root is assumed (the first top-level `-` is treated as the root).
- `#dim` turns a node's text color gray. If `node-render` draws shapes (circles, etc.), check `n.dimmed` and change the outline color yourself, as the example `circled` does.
- A `#side` value that does not fit the axis — `"left"`/`"right"` in a horizontal layout, `"above"`/`"below"` in a vertical one — is ignored, and the label goes to the default position.
- Passing `none` to `edge-marks` gives plain lines without arrowheads (internally the `marks` argument is omitted).
- Figures whose information sets span different depths of the tree cannot be aligned by the automatic layout. Use `selten-horse` for Selten's horse; other cases can be handled by writing a function with hand-placed coordinates (an extension).
- `#cont` takes only one successor (the representative node). The fan is circular when `level-sep` ≈ `sibling-sep`; if the two differ greatly, it looks elliptical.
