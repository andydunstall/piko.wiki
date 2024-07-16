To authenticate clients, Piko uses a [JSON Web Token (JWT)](https://jwt.io/) provided by your application. You can configure the Piko server with a secret key or public key to verify the client JWT. The JWT can also include Piko specific claims that the server will verify.

Each server port is configured separately, such as you may expose the 'upstream' port to the Internet so require authentication, but not require authentication on the 'proxy' port.

Piko supports HMAC, RSA, and ECDSA JWT algorithms, specifically HS256, HS384, HS512, RSA256, RSA384, RSA512, EC256, EC384, and EC512.

Each port has configuration:
```yaml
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
```

If any of the secret key or public key options are configured, then clients must include a valid JWT that can be verified by one of those keys.

Piko will verify the `exp` (expiry) and `iat` (issued at) claims if given.

You can also optionally configure the `audience` and `issuer` options, which Piko will use to verify the `aud` and `iss` JWT claims respectively. If empty Piko won't verify the claims.

Piko also supports JWTs with a configured set of endpoint IDs that the client can access using claim `piko.endpoints`. When configured on the 'proxy' port, this is the list of endpoints the client can connect to, or when configured on the 'upstream' port it is the endpoints the upstream can listen on. Such as if the JWT includes claim `"piko": {"endpoints": ["endpoint-123"]}`, it will be permitted to access
endpoint ID `endpoint-123` only. If the `piko.endpoints` claim is not given, the client can access any endpoint.