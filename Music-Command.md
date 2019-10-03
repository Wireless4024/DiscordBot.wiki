# Music

## backward
> use to seek position backward in second(s)
> > if number is empty default as 5sec

### Usage
```
<prefix>music backward [number]
<prefix>music bw [number]
<prefix>backward [number]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|number|amount of seconds to backward|false|
---
## bassboost
> use to toggle bassboost
> > if number is empty default as 5sec

### Usage
```
<prefix>music bassboost [level]
<prefix>music bb [level]
<prefix>bassboost [level]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|level|level of bassboost 1 or 2|false|
---
## clear
> use to clear queue

### Usage
```
<prefix>music clear
<prefix>music c
<prefix>clear
```
---
## forward
> use to seek position forward in second(s)
> > if number is empty default as 5sec

### Usage
```
<prefix>music forward [number]
<prefix>music fw [number]
<prefix>forward [number]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|number|amount of seconds to forward|false|
---
## j {join}
> use to join voice channel

### Usage

```
<prefix>music join
<prefix>music j
<prefix>j
```
---
## leave {leave}
> use to leave voice channel

### Usage

```
<prefix>music leave
<prefix>music l
<prefix>leave
```
---
## now
> use to get detail about current track

### Usage

```
<prefix>music now
<prefix>now
```
---
## p {play}
> use to play music from link or keyword
> > if text is empty will be same as pause command

### Usage
```
<prefix>music play [text]
<prefix>music p [text]
<prefix>p [text]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|text|url or keyword|true|
---
## pause
> use to toggle pause state of player

### Usage
```
<prefix>music pause
<prefix>pause
```
---
## previous
> use to leave voice channel

### Usage

```
<prefix>music previous
<prefix>music pv
<prefix>previous
```
---
## queue
> use to get all queue

### Usage

```
<prefix>music queue [page]
<prefix>music q [page]
<prefix>queue [page]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|page|page number|false|
---
## remove
> use to remove track in queue

### Usage

```
<prefix>music remove [position]
<prefix>music d [position]
<prefix>remove [position]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|position|position of track|true|
---
## s {skip}
> use to skip playing track

### Usage

```
<prefix>music skip
<prefix>music s
<prefix>s
```
---
## seek
> use to seek position to specified position

### Usage
```
<prefix>music seek [number]
<prefix>seek [number]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|number|amount of seconds to forward|false|
---
## v {volume}
> use to change volume

### Usage
```
<prefix>music volume [amount]
<prefix>music v [amount]
<prefix>v [amount]
```

### Parameter
|Name|Description|Required|
|:---:|-----------|:------:|
|amount|percent of volume|false|