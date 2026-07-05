# Bad Examples

## Secret in ARG

```dockerfile
ARG TOKEN
RUN curl -H "Authorization: Bearer $TOKEN" https://example.com/private
```

Secret values can appear in build history, logs, or caches.

## Root and Latest

```dockerfile
FROM node:latest
COPY . .
RUN npm install
CMD ["npm", "start"]
```

This combines mutable base drift, broad context copy, nondeterministic install, and root runtime defaults.

## Delete Later

```dockerfile
COPY id_rsa /root/.ssh/id_rsa
RUN git clone git@example.com:private/repo.git
RUN rm /root/.ssh/id_rsa
```

Deleting a file in a later layer does not remove it from earlier layers.

