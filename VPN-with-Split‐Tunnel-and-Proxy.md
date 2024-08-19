# Problem description
public WLAN hotspots are very comfy but are also a certain risk as the hotspot operator can read all connection data and draw certain conclusions about the use and the user.

It is therefore better to hide this “metadata” for public hotspots. There are basically two ways to do this:
- Use of a VPN
- Use of the Tor network

However, both approaches ultimately only shift the problem: instead of the hotspot operator, the VPN or Tor entry point operators can read the metadata.

It would therefore be better to operate your own VPN service and conceal the connection data centrally there.

Here, too, two problems become apparent:
- OpenVPN is implemented single-threaded on the server, so that many connections generate a high load and a “split tunnel” configuration should preferably be used to use less critical connections without VPN -- which then contradicts exactly the goal of “running all network traffic via VPN” :-( 
- Wireguard uses UDP, which is not supported in all networks or is even prevented in many free WLANs

# Solution
The remedy is therefore a TCP-based WireGuard implementation such as [EduVPN](https://www.eduvpn.org/running-wireguard-over-tcp-a-solution-for-udp-blocking-issues/)

So wrapping the UDP packages in a TCP package using [proxyguard](https://codeberg.org/eduVPN/proxyguard)

# further requirements
The outlined solution works fine if all traffic should be treated the same way, but what if you also want to access your own, private network at home?

In this case the traffic must be split between the common, that just should run over the VPN server and the private that must be routed into your own network.
