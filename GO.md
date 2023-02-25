https://stackoverflow.com/questions/33089523/how-to-mark-golang-struct-as-implementing-interface
type T struct{}
var _ I = T{}       // Verify that T implements I.
var _ I = (*T)(nil) // Verify that *T implements I.