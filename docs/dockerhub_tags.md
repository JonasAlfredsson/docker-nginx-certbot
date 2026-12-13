# Available Image Tags
The `latest` tag will always build the head of the
[master branch][master-branch], so please use a more specific one if you can
since master should not be considered "stable".

All the tags since `2.0.0` are built for the following architectures:

- linux/amd64
- linux/386 (:warning: not available for [Alpine][alpine-i386] since Nginx `v1.21.0`)
- linux/arm64
- linux/arm/v7 (:warning: not available for Alpine since [tag `v3.1.2`][alpine-armv7])

and it is possible to append `-alpine` to any tag from `2.0.1` to get an Alpine
based image instead. The less specific tags will move as those more specific
are updated.


| Major | Minor | Patch | Nginx              |
| ----: | ----: | ----: | :----------------- |
| 6     | 6.2   | 6.2.0 | 6.2.0-nginx1.31.11 |
|       |       |       | 6.2.0-nginx1.31.10 |
|       |       |       | 6.2.0-nginx1.31.9  |
|       |       |       | 6.2.0-nginx1.31.8  |
|       |       |       | 6.2.0-nginx1.31.7  |
|       |       |       | 6.2.0-nginx1.31.6  |
|       |       |       | 6.2.0-nginx1.31.5  |
|       |       |       | 6.2.0-nginx1.31.4  |
|       |       |       | 6.2.0-nginx1.31.3  |
|       |       |       | 6.2.0-nginx1.31.2  |
|       |       |       | 6.2.0-nginx1.31.1  |
|       |       |       | 6.2.0-nginx1.31.0  |
|       |       |       | 6.2.0-nginx1.29.8  |
|       |       |       | 6.2.0-nginx1.29.7  |
|       | 6.1   | 6.1.0 | 6.1.0-nginx1.29.7  |
|       |       |       | 6.1.0-nginx1.29.6  |
|       |       |       | 6.1.0-nginx1.29.5  |
|       | 6.0   | 6.0.1 | 6.0.1-nginx1.29.5  |
|       |       |       | 6.0.1-nginx1.29.4  |
|       |       |       | 6.0.1-nginx1.29.3  |
|       |       |       | 6.0.1-nginx1.29.2  |
|       |       |       | 6.0.1-nginx1.29.1  |
|       |       |       | 6.0.1-nginx1.29.0  |
|       |       | 6.0.0 | 6.0.0-nginx1.29.0  |
|       |       |       | 6.0.0-nginx1.28.0  |
| 5     | 5.6   | 5.6.0 | 5.6.0-nginx1.28.0  |
|       |       |       | 5.6.0-nginx1.27.5  |
|       | 5.5   | 5.5.0 | 5.5.0-nginx1.27.5  |
|       | 5.4   | 5.4.1 | 5.4.1-nginx1.27.5  |
|       |       |       | 5.4.1-nginx1.27.4  |
|       |       | 5.4.0 | 5.4.0-nginx1.27.4  |
|       |       |       | 5.4.0-nginx1.27.3  |
|       |       |       | 5.4.0-nginx1.27.2  |
|       |       |       | 5.4.0-nginx1.27.0  |
|       | 5.3   | 5.3.0 | 5.3.0-nginx1.27.0  |
|       | 5.2   | 5.2.1 | 5.2.1-nginx1.27.0  |
|       |       | 5.2.0 | 5.2.0-nginx1.27.0  |
|       |       |       | 5.2.0-nginx1.26.0  |
|       | 5.1   | 5.1.1 | 5.1.1-nginx1.26.0  |
|       |       | 5.1.0 | 5.1.0-nginx1.26.0  |
|       |       |       | 5.1.0-nginx1.25.5  |
|       |       |       | 5.1.0-nginx1.25.4  |
|       | 5.0   | 5.0.1 | 5.0.1-nginx1.25.4  |
|       |       |       | 5.0.1-nginx1.25.3  |
|       |       | 5.0.0 | 5.0.0-nginx1.25.3  |
|       |       |       | 5.0.0-nginx1.25.2  |
| 4     | 4.3   | 4.3.0 | 4.3.0-nginx1.25.2  |
|       |       |       | 4.3.0-nginx1.25.1  |
|       | 4.2   | 4.2.1 | 4.2.1-nginx1.25.0  |
|       |       |       | 4.2.1-nginx1.23.4  |
|       |       | 4.2.0 | 4.2.0-nginx1.23.4  |
|       |       |       | 4.2.0-nginx1.23.3  |
|       | 4.1   | 4.1.0 | 4.1.0-nginx1.23.3  |
|       | 4.0   | 4.0.0 | 4.0.0-nginx1.23.3  |
| 3     | 3.3   | 3.3.1 | 3.3.1-nginx1.23.3  |
|       |       | 3.3.0 | 3.3.0-nginx1.23.3  |
|       | 3.2   | 3.2.2 | 3.2.2-nginx1.23.3  |
|       |       |       | 3.2.2-nginx1.23.2  |
|       |       | 3.2.1 | 3.2.1-nginx1.23.2  |
|       |       |       | 3.2.1-nginx1.23.1  |
|       |       | 3.2.0 | 3.2.0-nginx1.23.1  |
|       |       |       | 3.2.0-nginx1.23.0  |
|       | 3.1   | 3.1.3 | 3.1.3-nginx1.23.0  |
|       |       | 3.1.2 | 3.1.2-nginx1.23.0  |
|       |       |       | 3.1.2-nginx1.21.6  |
|       |       | 3.1.1 | 3.1.1-nginx1.21.6  |
|       |       | 3.1.0 | 3.1.0-nginx1.21.6  |
|       | 3.0   | 3.0.1 | 3.0.1-nginx1.21.6  |
|       |       |       | 3.0.1-nginx1.21.5  |
|       |       |       | 3.0.1-nginx1.21.4  |
|       |       |       | 3.0.1-nginx1.21.3  |
|       |       | 3.0.0 | 3.0.0-nginx1.21.3  |
| 2     | 2.4   | 2.4.1 | 2.4.1-nginx1.21.3  |
|       |       |       | 2.4.1-nginx1.21.1  |
|       |       |       | 2.4.1-nginx1.21.0  |
|       |       | 2.4.0 | 2.4.0-nginx1.21.0  |
|       | 2.3   | 2.3.0 | 2.3.0-nginx1.21.0  |
|       | 2.2   | 2.2.0 | 2.2.0-nginx1.21.0  |
|       |       |       | 2.2.0-nginx1.19.10 |
|       | 2.1   | 2.1.0 | 2.1.0-nginx1.19.10 |
|       | 2.0   | 2.0.1 | 2.0.1-nginx1.19.10 |
|       |       | 2.0.0 | 2.0.0-nginx1.19.10 |
|       |       | 1.3.0 | 1.3.0-nginx1.19.10 |
|       |       |       | 1.3.0-nginx1.19.9  |
|       |       | 1.2.0 | 1.2.0-nginx1.19.9  |
|       |       |       | 1.2.0-nginx1.19.8  |
|       |       | 1.1.0 | 1.1.0-nginx1.19.8  |
|       |       |       | 1.1.0-nginx1.19.7  |
|       |       | 1.0.0 | 1.0.0-nginx1.19.7  |

[master-branch]: https://github.com/JonasAlfredsson/docker-nginx-certbot/tree/master
[alpine-i386]: https://github.com/JonasAlfredsson/docker-nginx-certbot/issues/77
[alpine-armv7]: https://github.com/JonasAlfredsson/docker-nginx-certbot/commit/3fc2d64d3f20aa2163598e57e59a95a79cde1f37
