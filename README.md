# koi

<p align="center">
<img alt="koi: worker pools for Go, with real types. A panda drops glowing pellets into a garden pond, and five koi fish each carry one." src=".github/assets/banner.webp" width="100%">
</p>

[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/koi/ci.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/koi/actions/workflows/ci.yaml)
[![coverage](https://img.shields.io/codecov/c/gh/1995parham/koi?style=flat-square&logo=codecov&logoColor=white)](https://codecov.io/gh/1995parham/koi)
[![Go reference](https://img.shields.io/badge/go-reference-00ADD8?style=flat-square&logo=go&logoColor=white)](https://pkg.go.dev/github.com/1995parham/koi)
[![Go 1.27 or newer](https://img.shields.io/badge/go-1.27%2B-00ADD8?style=flat-square&logo=go&logoColor=white)](go.mod)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-F97316?style=flat-square)](LICENSE)

Koi turns a function into a pool of workers. You put a worker into a pond, give it work, and read the results with their real type. Koi looks after the channels and the goroutines.

```go
pond := koi.NewPond[int, int]()
pond.MustRegisterWorker("square", koi.MustNewWorker(func(i int) int { return i * i }, 10, 4))

pond.AddWork("square", 7)
fmt.Println(<-pond.ResultChan("square")) // 49

pond.Close()
```

- 🧬 **Real types from start to end.** No `any`, and no type assertions on the results.
- 🏷️ **Workers have names.** Keep several in one pond, and send work to each by its name.
- 🎚️ **Each worker has its own size**: how many goroutines it runs, and how long its queue is.
- 🛬 **A clean stop.** `Close` finishes the work that was accepted. Work that comes later gets `ErrPondClosed`, not a panic.
- 🔥 **No result? No problem.** A worker of type `koi.NoReturn` has nothing that you must read.
- 🔁 **Change results on the way out** with `MapResults`, a generic method from Go 1.27.

## Install

```bash
go get github.com/1995parham/koi
```

## How it works

```mermaid
flowchart LR
    A(["AddWork"]) --> Q["queue"]
    subgraph pond ["pond: worker square"]
        Q --> G1["goroutine 1"] & G2["goroutine 2"] & G3["goroutine 3"]
    end
    G1 & G2 & G3 --> R(["ResultChan<br/>or MapResults"])

    classDef io fill:#FDBA74,stroke:#9A3412,color:#2A0F02
    classDef q fill:#F9A8D4,stroke:#9D174D,color:#3B0420
    classDef g fill:#5EEAD4,stroke:#0F766E,color:#04211D
    class A,R io
    class Q q
    class G1,G2,G3 g
```

`koi.MustNewWorker(fn, 10, 4)` makes a worker with a queue of 10 and 4 goroutines.

## Examples

Programs like these two are in [`example/`](example).

<details open>
<summary><b>Collect the results</b></summary>

<br>

```go
package main

import (
	"log"
	"strconv"

	"github.com/1995parham/koi"
)

const jobs = 5

func main() {
	pond := koi.NewPond[int, int]()
	defer pond.Close()

	square := func(i int) int {
		return i * i
	}

	pond.MustRegisterWorker("square", koi.MustNewWorker(square, jobs, jobs))

	// The pond knows only int, but this channel gives strings.
	labels := pond.MapResults("square", strconv.Itoa)

	for i := range jobs {
		if _, err := pond.AddWork("square", i); err != nil {
			log.Printf("error while adding job: %s\n", err)
		}
	}

	for range jobs {
		log.Println(<-labels)
	}
}
```

</details>

<details>
<summary><b>Work without a result</b></summary>

<br>

```go
package main

import (
	"log"
	"time"

	"github.com/1995parham/koi"
)

func main() {
	pond := koi.NewPond[int, koi.NoReturn]()

	printer := func(a int) koi.NoReturn {
		time.Sleep(time.Second)
		log.Println(a)

		return koi.None
	}

	pond.MustRegisterWorker("printer", koi.MustNewWorker(printer, 2, 10))

	for i := range 10 {
		if _, err := pond.AddWork("printer", i); err != nil {
			log.Printf("error while adding job: %s\n", err)
		}
	}

	// Close waits until every job is done.
	pond.Close()

	log.Println("all jobs done")
}
```

</details>

## API

| Call | What it does |
| --- | --- |
| `NewPond[T, E]()` | makes an empty pond, for work of type `T` and results of type `E` |
| `NewWorker(fn, queueSize, count)` | makes a worker from a `func(T) E` |
| `RegisterWorker(id, worker)` | checks a worker and starts it under a name |
| `AddWork(id, request)` | gives work to a worker, and returns its result channel |
| `ResultChan(id)` | the results of a worker, or `nil` when there is no such worker |
| `MapResults(id, fn)` | the results, passed through `fn` |
| `Close()` | finishes the accepted work and closes the result channels |

`MustNewWorker` and `MustRegisterWorker` panic instead of returning an error. The errors are `ErrWorkerNotFound`, `ErrPondClosed` and `ErrMinConcurrentCount`.

> [!IMPORTANT]
> Read the results of a worker with `ResultChan` **or** with `MapResults`, not both, because they take from the same channel. And do read them: when nobody does, the result channel fills up and the worker stops.

- `AddWork` waits when the queue is full, so the size of the queue limits how far you can get ahead.
- The channel of `MapResults` closes after `Close`, so a `range` over it ends by itself.
- Many goroutines can use one pond at the same time.

## The name

A koi is the colourful carp that people keep in garden ponds. This project began as a fork of [mehditeymorian/koi](https://github.com/mehditeymorian/koi), and it keeps the name and the spirit.

## License

[Apache-2.0](LICENSE). The illustration in the banner was made with an image model.
