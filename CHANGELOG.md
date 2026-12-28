# 5.25.0(2026-12-28)

- Update axios to 1.23.0

# 5.24.0(2026-12-08)

- Update axios to 1.22.0

# 5.23.0(2026-11-09)

- Update axios to 1.21.1

# 5.22.0(2026-11-02)

- Update axios to 1.21.0

# 5.21.0(2026-08-31)

- Update axios to 1.20.0

# 5.20.0(2026-08-03)

- Update axios to 1.19.0

# 5.19.0(2026-06-29)

- Update axios to 1.18.1

# 5.18.0(2026-06-15)

- Update axios to 1.18.0

# 5.17.0(2026-06-08)

- Update axios to 1.17.0

# 5.16.0(2026-05-18)

- Update axios to 1.16.1

# 5.15.0(2026-05-04)

- Update axios to 1.16.0

# 5.14.0(2026-04-27)

- Update axios to 1.15.2

# 5.13.0(2026-04-20)

- Update axios to 1.15.1

# 5.12.0(2026-04-13)

- Update axios to 1.15.0

# 5.11.0(2026-03-30)

- Update axios to 1.14.0

# 5.10.0(2026-03-02)

- Update axios to 1.13.6

# 5.9.0(2026-02-20)

- Update dev dependencies
- Update deprecated webpack config
- Add types for Deno

# 5.8.0(2026-02-17)

- Update axios to 1.13.5

# 5.7.0(2025-07-18)

- Update axios to 1.8.4

# 5.6.1(2024-01-30)

- Revert chai dependency from 5.X to 4.X

# 5.6.0(2024-01-30)

- Update axios to 1.6.7

# 5.5.0(2023-09-09)

- Update axios to 1.6.2

# 5.4.0(2023-09-09)

- Update axios to stable 1.4.0

# 5.3.0(2023-05-01)

- Update axios to stable 1.4.0

# 5.2.0(2022-11-02)

- Remove Promise wrapper

# 5.1.0(2022-10-08)

- Update axios to stable 1.1.2

# 5.0.0(2022-09-24)

- Breaking change: Reject entire error object from axios instead of just `error.response.data`

# 4.8.0(2022-07-10)

- Update Axios vesion 0.27.2

# 4.7.0(2022-03-17)

- Update Axios vesion 0.26.1

# 4.6.0(2022-01-18)

- Update Axios vesion 0.25.0

# 4.5.0(2021-12-01)

- Update Axios vesion 0.24.0

# 4.4.0(2021-10-17)

- Update Axios vesion 0.23.0

# 4.3.0(2021-10-10)

- Update Axios vesion 0.22.0

# 4.2.0(2021-09-06)

- Update Axios vesion 0.21.3

# 4.1.3(2021-03-17)

- Support overriding http method

# 4.1.2(2021-01-05)

- Update axios to v0.21.1

# 4.1.1(2020-12-11)

- Switch to github actions

# 4.0.1(2020-12-03)

- Remove logging from deno module

# 4.0.0(2020-12-01)

- Remove logging

# 3.5.0(2020-11-01)

- Update to axios v0.21
- Update webpack to v5

# 3.4.0(2020-09-08)

Update to axios v0.20

# 3.3.3(2020-08-12)

Update deps, fix deno tests again.

# 3.3.2(2020-07-01)

Fix deno tests

# 3.3.1(2020-04-26)

Update docs to point to deno.land for easy-soap-request deno module instead of github

# 3.3.0(2020-04-25)

## Added

### Deno support

- [#36] (https://github.com/circa10a/easy-soap-request/issues/36)

# 3.2.2(2020-04-08)

## Updated

Update dependencies

# 3.2.1 (2020-03-13)

## Fixed

- [#32] (https://github.com/circa10a/easy-soap-request/pull/32)

# 3.2.0 (2019-10-19)

## Fixed

- [#29] (https://github.com/circa10a/easy-soap-request/issues/29)

# 3.1.0(2019-10-09)

## Added

- Added `maxContentLength` parameter default of `Infinity`. See [axios docs](https://github.com/axios/axios#request-config)
- Added `extraOpts` parameter that can be used to pass more config options for axios so a library update frequency is lower

## Fixed

- [#27](https://github.com/circa10a/easy-soap-request/issues/27)

# 3.0.1(2019-10-02)

## Changed

- Fix typo in docs

# 3.0.0(2019-10-01)

## Changed

- Changed format of input parameters from positional to object to follow traditional javascript library patterns.

**Old format of input parameters:**

```javascript
const { response } = await soapRequest(url, headers, xml, 1000);
```

**New format of input parameters:**

```javascript
const { response } = await soapRequest({
  url: url,
  headers: headers,
  xml: xml,
  timeout: 1000,
});
```

## Updated

- Dependencies

## Added

- Added changelog(#24)
