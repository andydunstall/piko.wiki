The Piko server supports both YAML configuration and command-line flags.

The YAML file path can be set using `--config.path`.

See `piko server -h` for the available configuration options.

### Variable Substitution

When enabling `--config.expand-env`, Piko will expand environment variables
in the loaded YAML configuration. This will replace references to `${VAR}`
and `$VAR` with the corresponding environment variable.

If the environment variable is not defined, it will be replaced with an empty
string. You can also define a default value using form `${VAR:default}`.

### YAML Configuration

The server supports the following YAML configuration and default values (where all parameters have corresponding command line flags):

```yaml
proxy:
  # The host/port to listen for incoming proxy connections.
  #
  # If the host is unspecified it defaults to all listeners, such as
  # '--proxy.bind-addr :8000' will listen on '0.0.0.0:8000'.
  bind_addr: ":8000"

  # Proxy to advertise to other nodes in the cluster. This is the
  # address other nodes will used to forward proxy connections.
  #
  # Such as if the listen address is ':8000', the advertised address may be
  # '10.26.104.45:8000' or 'node1.cluster:8000'.
  #
  # By default, if the bind address includes an IP to bind to that will be used.
  # If the bind address does not include an IP (such as ':8000') the nodes
  # private IP will be used, such as a bind address of ':8000' may have an
  # advertise address of '10.26.104.14:8000'.
  advertise_addr: ""

  # Timeout when forwarding incoming requests to the upstream.
  timeout: 30s

  # Whether to log all incoming connections and requests.
  access_log: true

  http:
    # The maximum duration for reading the entire request, including the body. A
    # zero or negative value means there will be no timeout.
    read_timeout: 10s

    # The maximum duration for reading the request headers. If zero,
    # http.read-timeout is used.
    read_header_timeout: 10s

    # The maximum duration before timing out writes of the response.
    write_timeout: 10s

    # The maximum amount of time to wait for the next request when keep-alives are
    # enabled.
    idle_timeout: 5m0s

    # The maximum number of bytes the server will read parsing the request header's
    # keys and values, including the request line.
    max_header_bytes: 1048576

  auth:
    # Secret key to authenticate HMAC endpoint connection JWTs.
    hmac_secret_key: ""

    # Public key to authenticate RSA endpoint connection JWTs.
    rsa_public_key: ""

    # Public key to authenticate ECDSA endpoint connection JWTs.
    ecdsa_public_key: ""

    # Audience of endpoint connection JWT token to verify.
    #
    # If given the JWT 'aud' claim must match the given audience. Otherwise it
    # is ignored.
    audience: ""

    # Issuer of endpoint connection JWT token to verify.
    #
    # If given the JWT 'iss' claim must match the given issuer. Otherwise it
    # is ignored.
    issuer: ""

  tls:
    # Whether to enable TLS on the listener.
    #
    # If enabled must configure the cert and key.
    enabled: false

    # Path to the PEM encoded certificate file.
    cert: ""

    # Path to the PEM encoded key file.
    key: ""

upstream:
  # The host/port to listen for incoming upstream connections.
  #
  # If the host is unspecified it defaults to all listeners, such as
  # '--upstream.bind-addr :8001' will listen on '0.0.0.0:8001'.
  bind_addr: ":8001"

  auth:
    # Secret key to authenticate HMAC endpoint connection JWTs.
    hmac_secret_key: ""

    # Public key to authenticate RSA endpoint connection JWTs.
    rsa_public_key: ""

    # Public key to authenticate ECDSA endpoint connection JWTs.
    ecdsa_public_key: ""

    # Audience of endpoint connection JWT token to verify.
    #
    # If given the JWT 'aud' claim must match the given audience. Otherwise it
    # is ignored.
    audience: ""

    # Issuer of endpoint connection JWT token to verify.
    #
    # If given the JWT 'iss' claim must match the given issuer. Otherwise it
    # is ignored.
    issuer: ""

  rebalance:
    # Threshold is the threshold indicating when to rebalance.                                                                          
    #
    # Each node will rebalance if its number of local connections exceeds                                                               
    # the cluster average by the given threshold.                                                                                       
    #
    # Such as if the threshold is 0.2, the node will rebalance if it has                                                                
    # over 20% more connections than the cluster average.                                                                               
    #
    # Set the threshold to 0 to disable rebalancing.    
    threshold: 0.0

    # ShedRate is the percent of connections to drop every second when                                                                  
    # rebalancing (0-1).                                                                                                                
    # 
    # Such as if 0.005, the node will drop 0.5% of connections per second until                                                         
    # it is balanced.                                                                                                                   
    #
    # Note the rate is taken as a percent of the average number of connections                                                          
    # per node in the cluster, rather than the number of connections on the                                                             
    # local node. This ensures all nodes shed at the same rate.          
    shed_rate: 0.005

    # MinConns is the minimum number of local connections the node must have                                                            
    # before considering rebalancing.                                                                                                   
    #
    # This prevents excess rebalancing when the number of connections is                                                                
    # too small to matter.              
    min_conns: 50

  tls:
    # Whether to enable TLS on the listener.
    #
    # If enabled must configure the cert and key.
    enabled: false

    # Path to the PEM encoded certificate file.
    cert: ""

    # Path to the PEM encoded key file.
    key: ""

admin:
  # The host/port to listen for incoming admin connections.
  #
  # If the host is unspecified it defaults to all listeners, such as
  # '--admin.bind-addr :8002' will listen on '0.0.0.0:8002'.
  bind_addr: ":8002"

  # Admin listen address to advertise to other nodes in the cluster. This is the
  # address other nodes will used to forward admin requests.
  #
  # Such as if the listen address is ':8002', the advertised address may be
  # '10.26.104.45:8002' or 'node1.cluster:8002'.
  #
  # By default, if the bind address includes an IP to bind to that will be used.
  # If the bind address does not include an IP (such as ':8002') the nodes
  # private IP will be used, such as a bind address of ':8002' may have an
  # advertise address of '10.26.104.14:8002'.
  advertise_addr: ""

  auth:
    # Secret key to authenticate HMAC endpoint connection JWTs.
    hmac_secret_key: ""

    # Public key to authenticate RSA endpoint connection JWTs.
    rsa_public_key: ""

    # Public key to authenticate ECDSA endpoint connection JWTs.
    ecdsa_public_key: ""

    # Audience of endpoint connection JWT token to verify.
    #
    # If given the JWT 'aud' claim must match the given audience. Otherwise it
    # is ignored.
    audience: ""

    # Issuer of endpoint connection JWT token to verify.
    #
    # If given the JWT 'iss' claim must match the given issuer. Otherwise it
    # is ignored.
    issuer: ""

  tls:
    # Whether to enable TLS on the listener.
    #
    # If enabled must configure the cert and key.
    enabled: false

    # Path to the PEM encoded certificate file.
    cert: ""

    # Path to the PEM encoded key file.
    key: ""

cluster:
  # A unique identifier for the node in the cluster.
  #
  # By default a random ID will be generated for the node.
  node_id: ""

  # A prefix for the node ID.
  #
  # Piko will generate a unique random identifier for the node and append it to
  # the given prefix.
  #
  # Such as you could use the node or pod  name as a prefix, then add a unique
  # identifier to ensure the node ID is unique across restarts.
  node_id_prefix: ""

  # A list of addresses of members in the cluster to join.
  #
  # This may be either addresses of specific nodes, such as
  # '--cluster.join 10.26.104.14,10.26.104.75', or a domain that resolves to
  # the addresses of the nodes in the cluster (e.g. a Kubernetes headless
  # service), such as '--cluster.join piko.prod-piko-ns'.
  #
  # Each address must include the host, and may optionally include a port. If no
  # port is given, the gossip port of this node is used.
  #
  # Note each node propagates membership information to the other known nodes,
  # so the initial set of configured members only needs to be a subset of nodes.
  join: []

  # Whether the server node should abort if it is configured with more than one
  # node to join (excluding itself) but fails to join any members.
  abort_if_join_fails: true

  gossip:
    # The host/port to listen for inter-node gossip traffic.
    #
    # If the host is unspecified it defaults to all listeners, such as
    # a bind address of ':8003' will listen on '0.0.0.0:8003'.
    bind_addr: ":8003"

    # Gossip listen address to advertise to other nodes in the cluster. This is the
    # address other nodes will used to gossip with the node.
    #
    # Such as if the listen address is ':8003', the advertised address may be
    # '10.26.104.45:8003' or 'node1.cluster:8003'.
    #
    # By default, if the bind address includes an IP to bind to that will be used.
    # If the bind address does not include an IP (such as ':8003') the nodes
    # private IP will be used, such as a bind address of ':8003' may have an
    # advertise address of '10.26.104.14:8003'.
    advertise_addr: ""

    # The interval to initiate rounds of gossip.
    #
    # Each gossip round selects another known node to synchronize with.`,
    interval: 100ms

    # The maximum size of any packet sent.
    #
    # Depending on your networks MTU you may be able to increase to include more data
    # in each packet.
    max_packet_size: 1400

log:
    # Minimum log level to output.
    #
    # The available levels are 'debug', 'info', 'warn' and 'error'.
    level: info

    # Each log has a 'subsystem' field where the log occured.
    #
    # '--log.subsystems' enables all log levels for those given subsystems. This
    # can be useful to debug a particular subsystem without having to enable all
    # debug logs.
    #
    # Such as you can enable 'gossip' logs with '--log.subsystems gossip'.
    subsystems: []

# Maximum duration after a shutdown signal is received (SIGTERM or
# SIGINT) to gracefully shutdown the server node before terminating.
# This includes handling in-progress HTTP requests, gracefully closing
# connections to upstream listeners and announcing to the cluster the node is
# leaving.
grace_period: 1m0s
```