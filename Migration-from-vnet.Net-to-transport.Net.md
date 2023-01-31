### The old vnet.Net type

The [`vnet`](https://github.com/pion/transport/tree/master/vnet) (Virtual NETwork) package was introduced to facilitate integration tests by emulating a network stack in user-space to build. This allowed Pion to be tested against complex network topologies / NAT setups to ensure its correct operation.

It does so my providing alternative implementations of many functions provided by Go's standard `net` package.
These alternative functions are implemented as methods for a new `vnet.Net` type:

```go
package vnet

type Net struct { [...] }

func (n *Net) ListenUDP(network string, laddr *UDPAddr) (*UDPConn, error) {
    [...]
}

[...]
```

Whether the original `net` functions or alternative implementation of `vnet.Net` where used was decided by `vnet.Net` inself:

```go
func (n *Net) ListenUDP(network string, locAddr *net.UDPAddr) (UDPPacketConn, error) {
	// If virtual network instance `n.v` is not initialized
	// we fall back to the standard `net` package.
	if n.v == nil {
		return net.ListenUDP(network, locAddr)
	}

	return n.v.listenUDP(network, locAddr)
}
```

As the use of Go's standard `net` functions is widespread throughout the Pion code base, the respective `vnet.Net` instance needs to be passed to various network-related Pion modules like `pion/stun`, `pion/turn` and `pion/ice`. Ultimately, the `Net` type is also surfaced by `pion/webrtc`'s `SettingEngine`.

The initial implementation implemented `Net` as  a struct type whose methods where not an exact mapping of standard `net` functions.

### The new `transport.Net` interface

In `v2` of `pion/transport`, a new `transport.Net` interface was introduced to allow for different network stack implementations in Pion.

Initially, two implementations are provided:
- `stdnet.Net` a direct mapping to the standard `net` package, used for production
- `vnet.Net` the virtual network used for testing

In many places, Pion will automatically use a `stdnet.Net` if a `nil` pointer is provided for `transport.Net` (e.g. the webrtc `SettingEngine`).

The new `transport.Net` interface will allow users to provide  their own network stack in the future.
E.g. a virtual network implementation based on [`stv0g/gont`](https://github.com/stv0g/gont) which uses Linux kernel network namespaces rather than a userspace implementation.

In its current state `vnet.Net` only supports UDP sockets. Hence a virtual network implementation based on `stv0g/gont` could work around this limitation.

In addition, the new new interface is more closely aligned with the signatures of the `net` package.
This will allow use to eliminate any remaining direct calls to standard `net` functions which currently can still be found in some places of the Pion codespace.
