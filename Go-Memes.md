```go 
//https://go.dev/blog/loopvar-preview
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