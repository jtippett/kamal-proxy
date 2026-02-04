# Assessment: Cloudflare Tunnels Support in Kamal-Proxy

## Executive Summary

Adding direct Cloudflare Tunnels support to kamal-proxy is **technically feasible but not recommended** as a core feature. The integration complexity and scope creep outweigh the benefits, especially since cloudflared already works seamlessly alongside kamal-proxy with zero code changes. However, there are lighter-touch integration options worth considering.

---

## Understanding the Integration

### What Cloudflare Tunnels Does

Cloudflare Tunnel (via the `cloudflared` daemon) creates outbound-only encrypted connections from your infrastructure to Cloudflare's edge network. This eliminates the need for:
- Public IP addresses
- Open firewall ports
- Traditional SSL certificate management

Traffic flow: `Internet → Cloudflare Edge → cloudflared → Local Service`

### Current State: Already Works

Cloudflared can sit in front of kamal-proxy today with **no code changes**:

```
Internet → Cloudflare Edge → cloudflared → kamal-proxy:80 → backend services
```

Configuration example (`config.yaml` for cloudflared):
```yaml
tunnel: my-tunnel
credentials-file: /path/to/credentials.json
ingress:
  - hostname: app.example.com
    service: http://localhost:80
  - service: http_status:404
```

---

## Integration Approaches Analyzed

### Option A: External Composition (Recommended)

**Description**: Document and support running cloudflared alongside kamal-proxy as separate processes.

| Aspect | Assessment |
|--------|------------|
| Implementation effort | None (documentation only) |
| Maintenance burden | Minimal |
| User experience | Good - familiar pattern |
| Flexibility | Maximum - users control both independently |
| Complexity | Low |

**Recommendation**: ✅ **Pursue this approach**

### Option B: Configuration Synchronization

**Description**: Kamal-proxy dynamically updates cloudflared's ingress rules when services are deployed/removed.

| Aspect | Assessment |
|--------|------------|
| Implementation effort | Medium (2-4 weeks) |
| Maintenance burden | Medium - must track Cloudflare API changes |
| User experience | Better - automatic configuration |
| Flexibility | Reduced - coupled systems |
| Complexity | Medium |

**Technical considerations**:
- Cloudflare API only supports "replace all" for ingress rules ([GitHub issue #1437](https://github.com/cloudflare/cloudflared/issues/1437))
- Requires API token management with specific scopes
- Risk of partial failures leaving inconsistent state

**Recommendation**: ⚠️ **Consider as optional plugin/extension only**

### Option C: Embedded cloudflared

**Description**: Embed cloudflared's connection logic directly into kamal-proxy.

| Aspect | Assessment |
|--------|------------|
| Implementation effort | High (6-12 weeks) |
| Maintenance burden | High - must track cloudflared updates |
| User experience | Best - single binary |
| Flexibility | Reduced - tightly coupled |
| Complexity | High |

**Technical considerations**:
- cloudflared is open source Go ([github.com/cloudflare/cloudflared](https://pkg.go.dev/github.com/cloudflare/cloudflared/ingress))
- Could import as library, but creates version coupling
- cloudflared handles: QUIC/HTTP2 multiplexing, reconnection, load balancing across Cloudflare edge
- Significant protocol complexity (QUIC transport, edge authentication)

**Recommendation**: ❌ **Do not pursue** - too much scope creep

### Option D: Sidecar Lifecycle Management

**Description**: Kamal-proxy spawns and manages cloudflared as a subprocess.

| Aspect | Assessment |
|--------|------------|
| Implementation effort | Medium (3-5 weeks) |
| Maintenance burden | Medium |
| User experience | Good - simplified deployment |
| Flexibility | Medium |
| Complexity | Medium |

**Technical considerations**:
- Process supervision adds complexity
- Config file generation on service changes
- Restart/reload coordination
- Exit code handling

**Recommendation**: ⚠️ **Consider only if strong user demand**

---

## Architecture Compatibility Analysis

### Kamal-Proxy Strengths for This Integration

1. **Go codebase** - Same language as cloudflared enables easy API integration
2. **Service-aware** - Already tracks services, hosts, and paths
3. **State persistence** - Could extend to store tunnel configuration
4. **RPC interface** - Could expose tunnel management commands
5. **Middleware pattern** - Clean extension points exist

### Kamal-Proxy Design Philosophy Conflicts

1. **Single-purpose focus** - kamal-proxy solves zero-downtime deployments, not networking
2. **Minimal dependencies** - Currently has no external service dependencies
3. **Operator-controlled** - Designed for self-hosted infrastructure
4. **No cloud vendor lock-in** - Adding Cloudflare support creates implicit vendor dependency

---

## Technical Feasibility Deep Dive

### If Option B (Configuration Sync) Were Implemented

Required Cloudflare API interactions:
```go
// Create/update tunnel configuration
PUT /accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations

// Required API token scopes:
// - Zone:Zone:Read
// - Zone:DNS:Edit
// - Account:Cloudflare Tunnel:Edit
```

Mapping kamal-proxy concepts to cloudflared ingress:
```yaml
# kamal-proxy service
service:
  name: myapp
  hosts: ["app.example.com"]
  target: "localhost:3000"

# Equivalent cloudflared ingress rule
ingress:
  - hostname: app.example.com
    service: http://localhost:3000
```

Synchronization challenges:
1. kamal-proxy supports path prefixes; cloudflared ingress rules do too
2. kamal-proxy has rollout/canary; cloudflared has no equivalent (would bypass)
3. TLS termination happens at Cloudflare edge, not kamal-proxy
4. kamal-proxy health checks are internal; cloudflared has separate health check config

### Configuration Schema (Hypothetical)

```yaml
# kamal-proxy config extension
cloudflare:
  enabled: true
  tunnel_id: "abc123"
  account_id: "def456"
  api_token_env: "CLOUDFLARE_API_TOKEN"
  auto_sync: true
  default_origin: "http://localhost:80"
```

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Cloudflare API changes break integration | Medium | High | Version-pin API, test in CI |
| Token/credential exposure | Low | Critical | Env var only, never persist |
| Split-brain configuration state | Medium | Medium | Single source of truth design |
| Performance overhead from API calls | Low | Low | Batch updates, debounce |
| User confusion about TLS handling | High | Medium | Clear documentation |
| Vendor lock-in concerns | Medium | Medium | Keep as optional feature |

---

## Recommendation

### Immediate Actions (Low Effort, High Value)

1. **Documentation**: Add a guide for running kamal-proxy behind cloudflared
2. **Example**: Provide Docker Compose example with both services
3. **Health check compatibility**: Ensure kamal-proxy's `/up` endpoint works well with cloudflared's health checks

### Future Consideration (If User Demand Exists)

1. **Optional plugin**: Configuration sync as a separate binary/module
2. **Webhook integration**: Fire webhooks on service changes that external tools can consume
3. **Config export**: Command to export current service state in cloudflared ingress format

### Not Recommended

1. Embedding cloudflared functionality
2. Making Cloudflare a core dependency
3. Any integration that requires Cloudflare for basic operation

---

## Conclusion

Kamal-proxy and cloudflared serve complementary but distinct purposes:

| Tool | Primary Purpose |
|------|-----------------|
| kamal-proxy | Zero-downtime deployments, load balancing, health checks |
| cloudflared | Secure edge connectivity, DDoS protection, global distribution |

The cleanest architecture keeps them as separate concerns that compose well together. Direct integration adds complexity without proportional benefit, since the current "run both" approach already provides full functionality.

**Verdict**: Focus kamal-proxy on its core mission. Support Cloudflare Tunnels through documentation and examples rather than code integration.

---

## References

- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [Cloudflare Tunnel Configuration File](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/)
- [cloudflared Go Package](https://pkg.go.dev/github.com/cloudflare/cloudflared/ingress)
- [Cloudflare Tunnel Ingress Controller for Kubernetes](https://github.com/STRRL/cloudflare-tunnel-ingress-controller)
- [Create Tunnel via API](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel-api/)
