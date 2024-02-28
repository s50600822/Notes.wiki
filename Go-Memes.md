```go 
//Fixed since Go 1.21 - https://go.dev/blog/loopvar-preview
// docker run --rm -v "$(pwd)":/go/src/app -w /go/src/app golang:1.21   go run l.go
// docker run --rm -v "$(pwd)":/go/src/app -w /go/src/app golang:1.22.0 go run l.go
func main() {
    done := make(chan bool)

    values := []string{"a", "b", "c"}
    for _, v := range values {
        go func() {
            fmt.Println(v) // all 'c'
            done <- true
        }()
    }
    for _ = range values {
        <-done
    }
}
```

<img width="1009" alt="Screenshot 2023-10-21 at 6 49 18 am" src="https://github.com/s50600822/Notes/assets/5586453/e6c2fdd2-3ff7-497a-8ef8-f9cd7165dcda">

