
# 2026121901# 接上 Vercel 的 Neon 整合後會自動產生，不用手動填
DATABASE_URL=
# 後台管理密碼（自己設）
ADMIN_PASSWORD=

node_modules
.next
.env
.env.local
.vercel

{ "compilerOptions": { "baseUrl": ".", "paths": { "@/*": ["./*"] } } }

/** @type {import('next').NextConfig} */
const nextConfig = {};
export default nextConfig;

{
  "name": "leave-policy-rag-bot",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "@neondatabase/serverless": "^1.2.2",
    "next": "^16.5.3",
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  }
}

{
  "name": "leave-policy-rag-bot",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "leave-policy-rag-bot",
      "version": "1.0.0",
      "dependencies": {
        "@neondatabase/serverless": "^1.2.2",
        "next": "^16.5.3",
        "react": "^19.3.1",
        "react-dom": "^19.3.1"
      }
    },
    "node_modules/@emnapi/runtime": {
      "version": "1.11.3",
      "resolved": "https://registry.npmjs.org/@emnapi/runtime/-/runtime-1.11.3.tgz",
      "integrity": "sha512-Xz4Tpyki7XyrpbUK1jR1AhdAdaXyhhY4lZ3neLodmhpuWfy2PAQN5B46sAiU4liOXGLkHypn/qU+jvfWSCYYLA==",
      "license": "MIT",
      "optional": true,
      "dependencies": {
        "tslib": "^2.4.0"
      }
    },
    "node_modules/@img/colour": {
      "version": "1.1.0",
      "resolved": "https://registry.npmjs.org/@img/colour/-/colour-1.1.0.tgz",
      "integrity": "sha512-Td76q7j57o/tLVdgS746cYARfSyxk8iEfRxewL9h4OMzYhbW4TAcppl0mT4eyqXddh6L/jwoM75mo7ixa/pCeQ==",
      "license": "MIT",
      "optional": true,
      "engines": {
        "node": ">=18"
      }
    },
    "node_modules/@img/sharp-darwin-arm64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-arm64/-/sharp-darwin-arm64-0.35.6.tgz",
      "integrity": "sha512-KYADSb7k/uEBsH4qROTt7d3Kyw/6EhJ7U3cfAnS3lNLahelMWpLkCNkkYQEcC0fvo2B5v4zbRS+iNvcARKS57A==",
      "cpu": [
        "arm64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-darwin-arm64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-darwin-x64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-darwin-x64/-/sharp-darwin-x64-0.35.6.tgz",
      "integrity": "sha512-JmPryNzWaIMVgJp0wtGH9Cnzg2y9iZBCh0ZpydpjX81GrrJ6TV5fdZ2iqY/41dzXZNi7zUfNCrOEO/gyxb9WzA==",
      "cpu": [
        "x64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-darwin-x64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-freebsd-wasm32": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-freebsd-wasm32/-/sharp-freebsd-wasm32-0.35.6.tgz",
      "integrity": "sha512-LJKJXPzEEodPm/sxojGM3Hyw+ZRLEyiGWb7kbFSKp45Myu5z6Nz8AtXvPxRPYLqrovf57fVx2vMJjp8QpyK1kw==",
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "freebsd"
      ],
      "dependencies": {
        "@img/sharp-wasm32": "0.35.6"
      },
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-darwin-arm64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-darwin-arm64/-/sharp-libvips-darwin-arm64-1.3.5.tgz",
      "integrity": "sha512-MJiGpG6czDeMzK6UdnrrCLYJEouGtLtsqiZZK8MOk0i+GPuKQ+lcpt7Hdi28h5Q0PLGpgTSm1AdWtAxSn6CD+A==",
      "cpu": [
        "arm64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "darwin"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-darwin-x64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-darwin-x64/-/sharp-libvips-darwin-x64-1.3.5.tgz",
      "integrity": "sha512-jFJxbGYWkY2heVwjNBMGq0C3p/iXO185mnTXXHmMsSU++/gUJRKRaeyEkNXAMq4/G5S+0wgI9cgJi6uPI+N1xw==",
      "cpu": [
        "x64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "darwin"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-arm": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-arm/-/sharp-libvips-linux-arm-1.3.5.tgz",
      "integrity": "sha512-rxz62CIW3nu8nVQtjNzLsxU3I590vF3KyD5WIlGAxkFRAF8SRgCxuwJDxMUDFoRXDohHFuBO9l3KNOBY4FfPzQ==",
      "cpu": [
        "arm"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-arm64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-arm64/-/sharp-libvips-linux-arm64-1.3.5.tgz",
      "integrity": "sha512-uobFASVW42cKPBb+Vzk/ISzq9POzJ2BurZFvZqamTctzBxcAHc8mOBg3m+kxywHoDaOFziZeTg6uCcMv3s3vkA==",
      "cpu": [
        "arm64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-ppc64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-ppc64/-/sharp-libvips-linux-ppc64-1.3.5.tgz",
      "integrity": "sha512-GGNQrxW1GlzSrAYU1s0e6Uf8w24xefGnqxdeC5nebMq/3vG5zhn1nejvUOEmCP97K2W8OnE3jkz+mJiYZonR9g==",
      "cpu": [
        "ppc64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-riscv64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-riscv64/-/sharp-libvips-linux-riscv64-1.3.5.tgz",
      "integrity": "sha512-GPkVkpYZ0SUIntq4rVW5rdw9MDYCMHnRk4rk7jUb9kyBHaK4hZIyzaco5c4scbcOrihrx00ju2moYIVwaQb76g==",
      "cpu": [
        "riscv64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-s390x": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-s390x/-/sharp-libvips-linux-s390x-1.3.5.tgz",
      "integrity": "sha512-euEyiYAiYzQsQaMiD2ozdHIhv6z7zpQAQ/+DF4U+rK+WX5O/HOtoUG4gzE9RDG3SnH14fjmb0doIETOmSXIXnQ==",
      "cpu": [
        "s390x"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linux-x64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linux-x64/-/sharp-libvips-linux-x64-1.3.5.tgz",
      "integrity": "sha512-3VGDsRGFGVidz6AIeLWYxNlo6yZizVkEr0O3dgex6rsNHtCm6jgIj6bseSfOamn8Nq/Hcw6JZ9TxTT5ASjy+Sg==",
      "cpu": [
        "x64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linuxmusl-arm64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linuxmusl-arm64/-/sharp-libvips-linuxmusl-arm64-1.3.5.tgz",
      "integrity": "sha512-9HL8D3phclHet2O7tYDc2iCvXWwK53K2Aq8vAhyRP0sGlaaPkNrjPSIHB0Zv70OV/k2XEOfM/R/TOQZf5YqTuA==",
      "cpu": [
        "arm64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-libvips-linuxmusl-x64": {
      "version": "1.3.5",
      "resolved": "https://registry.npmjs.org/@img/sharp-libvips-linuxmusl-x64/-/sharp-libvips-linuxmusl-x64-1.3.5.tgz",
      "integrity": "sha512-jqKulDPZucLJvnGhItA8h48eIiV8NbN5pPhYfv2KOYAA7JhuKSLIyrkhXcSoOpeTGpp6M9ALEPWR3WSD1lWTFg==",
      "cpu": [
        "x64"
      ],
      "license": "LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "linux"
      ],
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-linux-arm": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-arm/-/sharp-linux-arm-0.35.6.tgz",
      "integrity": "sha512-Bt+upJ9wz8U77LRFAX+Js8m4YV77rSJzQaproiujWp+iuGixrb5K7fiB45r4z6Ggr2bNKtwOTAAYz/QwfLtGjw==",
      "cpu": [
        "arm"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-arm": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linux-arm64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-arm64/-/sharp-linux-arm64-0.35.6.tgz",
      "integrity": "sha512-XcdFuf3VFqBnbe6GzK2HJVrm4qxZFjvVt7MUO3+kIY2vVVt92/6RgnFlyYPr2jIMMYh2L0u3y6Cu51W+vlDeXg==",
      "cpu": [
        "arm64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-arm64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linux-ppc64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-ppc64/-/sharp-linux-ppc64-0.35.6.tgz",
      "integrity": "sha512-kjOL3DyNNtMZp/yMMNjak5F0LrAB0tdkI23mq5vLBqKBbT/z4+Xm3BIt588j/1OIuj2/zT37B6HuuL65KLDUJQ==",
      "cpu": [
        "ppc64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-ppc64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linux-riscv64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-riscv64/-/sharp-linux-riscv64-0.35.6.tgz",
      "integrity": "sha512-Py3xmzx9Kdfon125Y8mhUxty+8HT002EZvXpO/5ChlBUssL7/wTsdioqe90ssgcKUacBIY6XPWDCNy3ga3vO7g==",
      "cpu": [
        "riscv64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-riscv64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linux-s390x": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-s390x/-/sharp-linux-s390x-0.35.6.tgz",
      "integrity": "sha512-zaUowlVkx7BNhLh4FwTiR3rPK24BzgdS31V2FBdYZPVPqCjevlWj+UyoEvAjUEsaVAIBBWvJ3ykExLgMAIz/rQ==",
      "cpu": [
        "s390x"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-s390x": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linux-x64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linux-x64/-/sharp-linux-x64-0.35.6.tgz",
      "integrity": "sha512-z3/TzV7HWy04uyYKJwZPoUIbiKeFhDZCfDbnSs8QidcXNT+EIWm5TqveYCRqcpN3prdZsG4rp58ImdPZXmeKQQ==",
      "cpu": [
        "x64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linux-x64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linuxmusl-arm64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linuxmusl-arm64/-/sharp-linuxmusl-arm64-0.35.6.tgz",
      "integrity": "sha512-1Zm1Fls7MArY5PYUDb9NXjm12oKCmhMoT0gd2u+gIzzXURtEe00Z7iBOYmgHmeSOk2vnQt1mQ73wvnRoWLT5Ag==",
      "cpu": [
        "arm64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linuxmusl-arm64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-linuxmusl-x64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-linuxmusl-x64/-/sharp-linuxmusl-x64-0.35.6.tgz",
      "integrity": "sha512-PW4giS1EckJ9xRssMaqByoapbipIlHqeisneFxzyMfe6DzWm7l0n7P/6pYXisNKVG0YCLpGi2O7SHlap0qn7Fg==",
      "cpu": [
        "x64"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-libvips-linuxmusl-x64": "1.3.5"
      }
    },
    "node_modules/@img/sharp-wasm32": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-wasm32/-/sharp-wasm32-0.35.6.tgz",
      "integrity": "sha512-rHnklXQRJbyqcbSXK6mKSep9M9XM70xtiYQfwmlgzlWDgXutzvDXRL8Si2lYleuypW1VENqZoupsiKJEaS0kjg==",
      "license": "Apache-2.0 AND LGPL-3.0-or-later AND MIT",
      "optional": true,
      "dependencies": {
        "@emnapi/runtime": "^1.11.3"
      },
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-webcontainers-wasm32": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-webcontainers-wasm32/-/sharp-webcontainers-wasm32-0.35.6.tgz",
      "integrity": "sha512-N7Bw58M1wpNGLdW7i0PQ79Mrp9btFePJEee68kD1ucxBcMbEwbQHGrzClqDZ1S7eNDK5LuSqs661VwW9LilAlA==",
      "cpu": [
        "wasm32"
      ],
      "license": "Apache-2.0",
      "optional": true,
      "dependencies": {
        "@img/sharp-wasm32": "0.35.6"
      },
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-win32-arm64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-win32-arm64/-/sharp-win32-arm64-0.35.6.tgz",
      "integrity": "sha512-KpzGhqW+gri4DQI2qWNSWFluXyX6Ads+9I+zAvfTzBJGPV77M8fx7pNSrt/U9LiYpgQwLFxINl0QpKckYD5h3A==",
      "cpu": [
        "arm64"
      ],
      "license": "Apache-2.0 AND LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-win32-ia32": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-win32-ia32/-/sharp-win32-ia32-0.35.6.tgz",
      "integrity": "sha512-c/6yly6sQDY0C4f95WJ798K6pkzVETMrxCoWeaZAS7G/GKdQAgJXZZ410KhTle0xsmVYn1APJgiuSERRIgX4FQ==",
      "cpu": [
        "ia32"
      ],
      "license": "Apache-2.0 AND LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": "^20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@img/sharp-win32-x64": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/@img/sharp-win32-x64/-/sharp-win32-x64-0.35.6.tgz",
      "integrity": "sha512-EUgDbmorr4LYwGXHxhioVad3HkCu3kFVuuDzIQqEKrk6XwOCxXEIgqQchMdZpzfb1rnWLa/jDlC2ZLU5hz6zNQ==",
      "cpu": [
        "x64"
      ],
      "license": "Apache-2.0 AND LGPL-3.0-or-later",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      }
    },
    "node_modules/@neondatabase/serverless": {
      "version": "1.2.2",
      "resolved": "https://registry.npmjs.org/@neondatabase/serverless/-/serverless-1.2.2.tgz",
      "integrity": "sha512-Zkq+/V9o34IKntqe8c0JMjxQ+MLF/t695x4IXHMKchHk/rn8rqpC1oZ3qouh1UFMDr/nRlrCtSlcsaxTmeclJg==",
      "license": "MIT",
      "engines": {
        "node": ">=19.0.0"
      }
    },
    "node_modules/@next/env": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/env/-/env-16.5.3.tgz",
      "integrity": "sha512-nbG6LWUHzmaOmclRdHMWDlSUXqnCcYGlnDjSWCWt5YeuKNsRec3GQaBuG6mdK1lDYPnGTm6eurl7qbI4rwadwA==",
      "license": "MIT"
    },
    "node_modules/@next/safe-image-optimization": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization/-/safe-image-optimization-0.0.5.tgz",
      "integrity": "sha512-KlYlGEYo8Jc80n00QN9d2UALO5V92sk8/b7iR1/AFgVEtmU+gXK5OWCSBIt+a3+jUPe4clOXEi8LaQuXVKEbLw==",
      "license": "MIT",
      "engines": {
        "node": ">= 20.9.0"
      },
      "optionalDependencies": {
        "@next/safe-image-optimization-darwin-arm64": "0.0.5",
        "@next/safe-image-optimization-darwin-x64": "0.0.5",
        "@next/safe-image-optimization-freebsd-wasm": "0.0.5",
        "@next/safe-image-optimization-linux-arm64-gnu": "0.0.5",
        "@next/safe-image-optimization-linux-arm64-musl": "0.0.5",
        "@next/safe-image-optimization-linux-riscv64-gnu": "0.0.5",
        "@next/safe-image-optimization-linux-x64-gnu": "0.0.5",
        "@next/safe-image-optimization-linux-x64-musl": "0.0.5",
        "@next/safe-image-optimization-webcontainers-wasm": "0.0.5",
        "@next/safe-image-optimization-win32-arm64-msvc": "0.0.5",
        "@next/safe-image-optimization-win32-x64-msvc": "0.0.5"
      },
      "peerDependencies": {
        "@next/safe-image-optimization-wasm32": "0.0.5"
      },
      "peerDependenciesMeta": {
        "@next/safe-image-optimization-wasm32": {
          "optional": true
        }
      }
    },
    "node_modules/@next/safe-image-optimization-darwin-arm64": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-darwin-arm64/-/safe-image-optimization-darwin-arm64-0.0.5.tgz",
      "integrity": "sha512-eLmNqQUXb15/Rxdax/VJAgumutFqlSs5pcWYFYv/34UXaI9uTaguhBcPCkSlJWzrpmtLhDWR/iF86efmmcglJA==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@next/safe-image-optimization-darwin-x64": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-darwin-x64/-/safe-image-optimization-darwin-x64-0.0.5.tgz",
      "integrity": "sha512-SpqHyvCK+jtk3M+59OVW03TMhBzTiCIUBsXyRljwywbY55TaihFHeh0LbIxEx4jICQ/bSP/WtaD4CzBjYqU8Jg==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ]
    },
    "node_modules/@next/safe-image-optimization-freebsd-wasm": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-freebsd-wasm/-/safe-image-optimization-freebsd-wasm-0.0.5.tgz",
      "integrity": "sha512-S/xpJgpT896h4810OAeeuktMUvpYZkufyZNmtJt1IqJ//0a/nRrDjS8gN2UZZqkdiZ26mGYQCxBj8TpObcDzHg==",
      "license": "MIT",
      "optional": true,
      "os": [
        "freebsd"
      ]
    },
    "node_modules/@next/safe-image-optimization-linux-arm64-gnu": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-linux-arm64-gnu/-/safe-image-optimization-linux-arm64-gnu-0.0.5.tgz",
      "integrity": "sha512-pZYheG6IhQq12VBIdLtUAtbq1yPNzNQEYfqZJXqtQ1+P19rejv44Wxrtfe3JaAciOo+UTXeM+rS9FICrwWJ7/w==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@next/safe-image-optimization-linux-arm64-musl": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-linux-arm64-musl/-/safe-image-optimization-linux-arm64-musl-0.0.5.tgz",
      "integrity": "sha512-g2lSdTmpnU2ULugbJtNhzhV669YSpPY6byzu7YV/7qV03jbqagfH8P4YimUAsh19WXNqggSYbdR1UlQ//z1n1Q==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@next/safe-image-optimization-linux-riscv64-gnu": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-linux-riscv64-gnu/-/safe-image-optimization-linux-riscv64-gnu-0.0.5.tgz",
      "integrity": "sha512-N1R6Dznkh17P0YMNCBQ51L92wEsiDP9aN8XyscAl0oCV7wUopTKLK48FY7WQRNh24jwmOOUDW7IN+QL5ULN8TA==",
      "cpu": [
        "riscv64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@next/safe-image-optimization-linux-x64-gnu": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-linux-x64-gnu/-/safe-image-optimization-linux-x64-gnu-0.0.5.tgz",
      "integrity": "sha512-rxBGESBTQdfisRmo+FgeQCVlPW5MQNLG3A6SSRsXNvQKO7K94jeVcauKNC/q1XVLbLxESBIyCEl8Gn766IqZiw==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@next/safe-image-optimization-linux-x64-musl": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-linux-x64-musl/-/safe-image-optimization-linux-x64-musl-0.0.5.tgz",
      "integrity": "sha512-KEi4amkdIZWcjhs8p1oadtcyYMJFczwgmv3yuwoCFevOf1X2Xz0nkM1zu6HFnwOUQMqnzpMaDccxBkGovbPqtg==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ]
    },
    "node_modules/@next/safe-image-optimization-webcontainers-wasm": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-webcontainers-wasm/-/safe-image-optimization-webcontainers-wasm-0.0.5.tgz",
      "integrity": "sha512-IhmSJ+5fTIVQW8bWqtviIQo43RZuiVmoJaCOB86Bi2tRrov1GdrFOvA9dboUJXy4sgCy38wxt2Ea0aLWLhG1+w==",
      "cpu": [
        "wasm32"
      ],
      "license": "MIT",
      "optional": true
    },
    "node_modules/@next/safe-image-optimization-win32-arm64-msvc": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-win32-arm64-msvc/-/safe-image-optimization-win32-arm64-msvc-0.0.5.tgz",
      "integrity": "sha512-P1NN2LzIXhZ79/F5VP+BURACSoqF7UnGT9Xm8fGFg4SHFRjxA3kT0czdEPkSkYOnNtpcUc5G4gkONBV9nTT4kQ==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@next/safe-image-optimization-win32-x64-msvc": {
      "version": "0.0.5",
      "resolved": "https://registry.npmjs.org/@next/safe-image-optimization-win32-x64-msvc/-/safe-image-optimization-win32-x64-msvc-0.0.5.tgz",
      "integrity": "sha512-TgGf3u/dnGZnnHd+BPBnZC80Uj7qt5ZGVF8sH2yc5+qTPZZERnqAhLW2/r6KTCdf/E0dIJWmka7KYOtyF5zqjw==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ]
    },
    "node_modules/@next/swc-darwin-arm64": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-darwin-arm64/-/swc-darwin-arm64-16.5.3.tgz",
      "integrity": "sha512-xo53+fVGnnL/jeFeLj0UvT9b1DV7g7MMok5prtyeyfZTITRXwEJCTZbD1i1GMB/imHrhgdRHoPyo7fZKxmIb4w==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-darwin-x64": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-darwin-x64/-/swc-darwin-x64-16.5.3.tgz",
      "integrity": "sha512-UvvF2wy1pJ/wWflVN5JyfGv2LZjJis9DkubPA3sEtEs6VQ6iYYycmCo4E90BluPY18QVm6cBgRShrpMAKpzzkA==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "darwin"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-linux-arm64-gnu": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-linux-arm64-gnu/-/swc-linux-arm64-gnu-16.5.3.tgz",
      "integrity": "sha512-WkT2WuWhFtTstXYxzg+v3tHkZb/+9ju4+ymnkUfcVGEFq7/gMFHTkgytLeirT8H9F3sHPvruCqIvrjfDoK2zTg==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-linux-arm64-musl": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-linux-arm64-musl/-/swc-linux-arm64-musl-16.5.3.tgz",
      "integrity": "sha512-SE6N1V+VNpyubI5A0ubBsFs2KLqyUoGLWdR79Wbm5K1xyzOO/37LbYREyQ+8DZtkZajTqDd0trj/9WMV7NNb7g==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-linux-x64-gnu": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-linux-x64-gnu/-/swc-linux-x64-gnu-16.5.3.tgz",
      "integrity": "sha512-a4NaZ57dpkNJdm82l+tzHht5LzPuM5zlHQ1dQfBAP2WMNSREJc9DGI34QHCHuKb6i5CrrvtG0nyaeTTdZoMLMA==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-linux-x64-musl": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-linux-x64-musl/-/swc-linux-x64-musl-16.5.3.tgz",
      "integrity": "sha512-fTRp3ylpYTflgPS0mK5JI0zQVpux2wO8plcuXA/NUb1QsvfGejG4uQREWtiGLwYePQy12UL/QbtUEUXPEbCC1Q==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "linux"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-win32-arm64-msvc": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-win32-arm64-msvc/-/swc-win32-arm64-msvc-16.5.3.tgz",
      "integrity": "sha512-zcyCKbHd5ICLWYVSxZlbexmkMsnMk0p+1n7/ZU2YiVOQ1A/hYBuxcJJxNBzb+DyTn09hxSpFiO7psgbBT0dxNg==",
      "cpu": [
        "arm64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@next/swc-win32-x64-msvc": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/@next/swc-win32-x64-msvc/-/swc-win32-x64-msvc-16.5.3.tgz",
      "integrity": "sha512-TwnpMTU8jLdN/bPCQpCebVV/8piHpVtp8hbKWoowMWNJnclFgWAgO9kfdqiFTes8E7CofNZSgOL6rgHh8NodUA==",
      "cpu": [
        "x64"
      ],
      "license": "MIT",
      "optional": true,
      "os": [
        "win32"
      ],
      "engines": {
        "node": ">= 10"
      }
    },
    "node_modules/@swc/helpers": {
      "version": "0.5.24",
      "resolved": "https://registry.npmjs.org/@swc/helpers/-/helpers-0.5.24.tgz",
      "integrity": "sha512-6tcXo4kA8HgGO7AVmawB57RYi/piBPYVHVcO6dXjX+SZw8GoHmi262sp4v2Ha2kNP9Cx84qei27yT+fjS1lxgg==",
      "license": "Apache-2.0"
    },
    "node_modules/baseline-browser-mapping": {
      "version": "2.11.45",
      "resolved": "https://registry.npmjs.org/baseline-browser-mapping/-/baseline-browser-mapping-2.11.45.tgz",
      "integrity": "sha512-jGxu1T0sEMbUclTZUWjvzFS07g157xXDJsNtift5Tj/j1anqGYRDV9YriaNBWImKyzOMvKS4VLP7azfl4D4gWQ==",
      "license": "Apache-2.0",
      "bin": {
        "baseline-browser-mapping": "dist/cli.cjs"
      },
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/caniuse-lite": {
      "version": "1.0.30001835",
      "resolved": "https://registry.npmjs.org/caniuse-lite/-/caniuse-lite-1.0.30001835.tgz",
      "integrity": "sha512-IG9v1v4TDMba/t3JZ1D1z1N+t2WIkFg3OnHbYwKR0tgbFbDK86BjYKUF1tPV4AzSESzvrSEDCPHvNs6oL5oyww==",
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/browserslist"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/caniuse-lite"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "CC-BY-4.0"
    },
    "node_modules/client-only": {
      "version": "0.0.1",
      "resolved": "https://registry.npmjs.org/client-only/-/client-only-0.0.1.tgz",
      "integrity": "sha512-IV3Ou0jSMzZrd3pZ48nLkT9DA7Ag1pnPzaiQhpW7c3RbcqqzvzzVu+L8gfqMp/8IM2MQtSiqaCxrrcfu8I8rMA==",
      "license": "MIT"
    },
    "node_modules/detect-libc": {
      "version": "2.1.2",
      "resolved": "https://registry.npmjs.org/detect-libc/-/detect-libc-2.1.2.tgz",
      "integrity": "sha512-Btj2BOOO83o3WyH59e8MgXsxEQVcarkUOpEYrubB0urwnN10yQ364rsiByU11nZlqWYZm05i/of7io4mzihBtQ==",
      "license": "Apache-2.0",
      "optional": true,
      "engines": {
        "node": ">=8"
      }
    },
    "node_modules/nanoid": {
      "version": "3.3.20",
      "resolved": "https://registry.npmjs.org/nanoid/-/nanoid-3.3.20.tgz",
      "integrity": "sha512-uKdg2G3GNCKQn9byYOpxbGqrT2fGO5KRt5J/8b3pok8rT6qxGWF6hxMyJiEYtAf+FVyYuD9hRaDqX5uPFYJ4ZQ==",
      "funding": [
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "bin": {
        "nanoid": "bin/nanoid.cjs"
      },
      "engines": {
        "node": "^10 || ^12 || ^13.7 || ^14 || >=15.0.1"
      }
    },
    "node_modules/next": {
      "version": "16.5.3",
      "resolved": "https://registry.npmjs.org/next/-/next-16.5.3.tgz",
      "integrity": "sha512-B70cRnJcU6bYtTNOp3dA2kQypTQ1hLvqUvKqK/nsuRDXOj6dMpsC3KLk2AFCE3ZAM22/9ZRRbnOkuonQN4k1tA==",
      "license": "MIT",
      "dependencies": {
        "@next/env": "16.5.3",
        "@next/safe-image-optimization": "0.0.5",
        "@swc/helpers": "0.5.24",
        "baseline-browser-mapping": "^2.9.19",
        "caniuse-lite": "^1.0.30001579",
        "postcss": "8.5.23",
        "styled-jsx": "5.1.6"
      },
      "bin": {
        "next": "dist/bin/next"
      },
      "engines": {
        "node": ">=20.9.0"
      },
      "optionalDependencies": {
        "@next/swc-darwin-arm64": "16.5.3",
        "@next/swc-darwin-x64": "16.5.3",
        "@next/swc-linux-arm64-gnu": "16.5.3",
        "@next/swc-linux-arm64-musl": "16.5.3",
        "@next/swc-linux-x64-gnu": "16.5.3",
        "@next/swc-linux-x64-musl": "16.5.3",
        "@next/swc-win32-arm64-msvc": "16.5.3",
        "@next/swc-win32-x64-msvc": "16.5.3",
        "sharp": "^0.35.6"
      },
      "peerDependencies": {
        "@opentelemetry/api": "^1.1.0",
        "@playwright/test": "^1.51.1",
        "babel-plugin-react-compiler": "*",
        "react": "^18.2.0 || 19.0.0-rc-de68d2f4-20241204 || ^19.0.0",
        "react-dom": "^18.2.0 || 19.0.0-rc-de68d2f4-20241204 || ^19.0.0",
        "sass": "^1.3.0"
      },
      "peerDependenciesMeta": {
        "@opentelemetry/api": {
          "optional": true
        },
        "@playwright/test": {
          "optional": true
        },
        "babel-plugin-react-compiler": {
          "optional": true
        },
        "sass": {
          "optional": true
        }
      }
    },
    "node_modules/picocolors": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/picocolors/-/picocolors-1.1.1.tgz",
      "integrity": "sha512-xceH2snhtb5M9liqDsmEw56le376mTZkEX/jEb/RxNFyegNul7eNslCXP9FDj/Lcu0X8KEyMceP2ntpaHrDEVA==",
      "license": "ISC"
    },
    "node_modules/postcss": {
      "version": "8.5.23",
      "resolved": "https://registry.npmjs.org/postcss/-/postcss-8.5.23.tgz",
      "integrity": "sha512-g50586zr4bZmwFiTlflMu8E0bDTb5I5gertgwAKmsdUlTQIhZtunzUlD1WSzwcVWPoAVpsrA6vlfCD7oXvRwgg==",
      "funding": [
        {
          "type": "opencollective",
          "url": "https://opencollective.com/postcss/"
        },
        {
          "type": "tidelift",
          "url": "https://tidelift.com/funding/github/npm/postcss"
        },
        {
          "type": "github",
          "url": "https://github.com/sponsors/ai"
        }
      ],
      "license": "MIT",
      "dependencies": {
        "nanoid": "^3.3.16",
        "picocolors": "^1.1.1",
        "source-map-js": "^1.2.1"
      },
      "engines": {
        "node": "^10 || ^12 || >=14"
      }
    },
    "node_modules/react": {
      "version": "19.3.1",
      "resolved": "https://registry.npmjs.org/react/-/react-19.3.1.tgz",
      "integrity": "sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw==",
      "license": "MIT",
      "engines": {
        "node": ">=0.10.0"
      }
    },
    "node_modules/react-dom": {
      "version": "19.3.1",
      "resolved": "https://registry.npmjs.org/react-dom/-/react-dom-19.3.1.tgz",
      "integrity": "sha512-Y0bARz53lhEC1NMCASs0/j+faB/zqt3R8hpvg1e8+61ZVJ4UL0UdC4cBbXfZMcIuhrfgeILTLe+ZeBCavQPtKQ==",
      "license": "MIT",
      "dependencies": {
        "scheduler": "^0.28.0"
      },
      "peerDependencies": {
        "react": "^19.3.1"
      }
    },
    "node_modules/scheduler": {
      "version": "0.28.0",
      "resolved": "https://registry.npmjs.org/scheduler/-/scheduler-0.28.0.tgz",
      "integrity": "sha512-juorfCmIkIw8tT+p5BXSm6PJjQF/ycEYmKyzURCIt/RaZIhL+PulbQ9Yu2z1HdOJDdqDTlxA1+xKBmHXJsczAw==",
      "license": "MIT"
    },
    "node_modules/semver": {
      "version": "7.8.6",
      "resolved": "https://registry.npmjs.org/semver/-/semver-7.8.6.tgz",
      "integrity": "sha512-9lpSSU4Mly3mrtruwLs1eLK6+gzbzqeBFwRNjIjE+9LuDpWdYctrQlQ3ej1Ilgi7gknpsTRnPoLP8DpCHqHIJw==",
      "license": "ISC",
      "optional": true,
      "bin": {
        "semver": "bin/semver.js"
      },
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/sharp": {
      "version": "0.35.6",
      "resolved": "https://registry.npmjs.org/sharp/-/sharp-0.35.6.tgz",
      "integrity": "sha512-6MTx2/BiKtKIqmYG49Rovjaw9pSk/CM8w4Dy6gMCPFKw+ZpK/icwIJQnEGlkIzCR+HS4arUBzxNM6sE9CgNyeA==",
      "license": "Apache-2.0",
      "optional": true,
      "dependencies": {
        "@img/colour": "^1.1.0",
        "detect-libc": "^2.1.2",
        "semver": "^7.8.6"
      },
      "engines": {
        "node": ">=20.9.0"
      },
      "funding": {
        "url": "https://opencollective.com/libvips"
      },
      "optionalDependencies": {
        "@img/sharp-darwin-arm64": "0.35.6",
        "@img/sharp-darwin-x64": "0.35.6",
        "@img/sharp-freebsd-wasm32": "0.35.6",
        "@img/sharp-libvips-darwin-arm64": "1.3.5",
        "@img/sharp-libvips-darwin-x64": "1.3.5",
        "@img/sharp-libvips-linux-arm": "1.3.5",
        "@img/sharp-libvips-linux-arm64": "1.3.5",
        "@img/sharp-libvips-linux-ppc64": "1.3.5",
        "@img/sharp-libvips-linux-riscv64": "1.3.5",
        "@img/sharp-libvips-linux-s390x": "1.3.5",
        "@img/sharp-libvips-linux-x64": "1.3.5",
        "@img/sharp-libvips-linuxmusl-arm64": "1.3.5",
        "@img/sharp-libvips-linuxmusl-x64": "1.3.5",
        "@img/sharp-linux-arm": "0.35.6",
        "@img/sharp-linux-arm64": "0.35.6",
        "@img/sharp-linux-ppc64": "0.35.6",
        "@img/sharp-linux-riscv64": "0.35.6",
        "@img/sharp-linux-s390x": "0.35.6",
        "@img/sharp-linux-x64": "0.35.6",
        "@img/sharp-linuxmusl-arm64": "0.35.6",
        "@img/sharp-linuxmusl-x64": "0.35.6",
        "@img/sharp-webcontainers-wasm32": "0.35.6",
        "@img/sharp-win32-arm64": "0.35.6",
        "@img/sharp-win32-ia32": "0.35.6",
        "@img/sharp-win32-x64": "0.35.6"
      },
      "peerDependenciesMeta": {
        "@types/node": {
          "optional": true
        }
      }
    },
    "node_modules/source-map-js": {
      "version": "1.3.0",
      "resolved": "https://registry.npmjs.org/source-map-js/-/source-map-js-1.3.0.tgz",
      "integrity": "sha512-pdUVfIWcK0kCgK831ibqkZDcL7I9zljjOu0TQFnA+fiQ6y1CYqYB7RkTOHHO45FGMg5P/Mvk/+4ToQ7gAYAL5Q==",
      "license": "BSD-3-Clause",
      "engines": {
        "node": ">=6.0.0"
      }
    },
    "node_modules/styled-jsx": {
      "version": "5.1.6",
      "resolved": "https://registry.npmjs.org/styled-jsx/-/styled-jsx-5.1.6.tgz",
      "integrity": "sha512-qSVyDTeMotdvQYoHWLNGwRFJHC+i+ZvdBRYosOFgC+Wg1vx4frN2/RG/NA7SYqqvKNLf39P2LSRA2pu6n0XYZA==",
      "license": "MIT",
      "dependencies": {
        "client-only": "0.0.1"
      },
      "engines": {
        "node": ">= 12.0.0"
      },
      "peerDependencies": {
        "react": ">= 16.8.0 || 17.x.x || ^18.0.0-0 || ^19.0.0-0"
      },
      "peerDependenciesMeta": {
        "@babel/core": {
          "optional": true
        },
        "babel-plugin-macros": {
          "optional": true
        }
      }
    },
    "node_modules/tslib": {
      "version": "2.9.1",
      "resolved": "https://registry.npmjs.org/tslib/-/tslib-2.9.1.tgz",
      "integrity": "sha512-a4Ux9VKuIMHsOS7ENbEq6hK2ZGYIT27Rtl0E4eD9KqwxhKiQeMZE/9xb3IdYwWaSOyIBQLExhQgXDTYoiCxnWA==",
      "license": "0BSD",
      "optional": true
    }
  }
}

# 請假條例機器人（RAG）

給員工問請假、加班、補休、特休規定的問答網站。PDF 由管理者在瀏覽器上傳，可以隨時增加或刪除，不用改程式。

## 架構重點

| 項目 | 做法 |
|---|---|
| PDF 解析 | 在**管理者的瀏覽器**裡完成（pdf.js），PDF 檔本身不上傳 |
| 知識庫 | 只存「文字段落＋向量」到 Neon，所有員工共用 |
| 索引 | 每段同時建 **OpenAI**（text-embedding-3-small）和 **Gemini**（gemini-embedding-001）兩份索引，再加關鍵字檢索保底 |
| API Key | 只存在**每個人自己的瀏覽器**（localStorage），瀏覽器直接呼叫 OpenAI／Gemini，不經過伺服器、不寫進 LOG |
| 備援 | 預設 Gemini 為主；失敗（額度用完、30 秒沒回應、模型錯誤）自動改用 OpenAI，可在設定切換主從。模型下架時會自動從清單挑一個可用的 |
| 速度 | 快速模式（降低模型思考）＋串流輸出；每則回答與 LOG 都記錄向量／檢索／首字／生成的分段耗時 |
| 文件衝突 | 每份文件標「等級」與「版本日期」。回答以等級高、日期新的為準，並在最後列出「⚠️ 版本差異提醒」 |
| LOG | 每次查詢寫入 Neon 的 `query_logs` 表（長期保存），同時寫到 Vercel Runtime Logs（即時查看）。後台可查看、匯出 CSV |

## 頁面

- `/`：員工問答頁。第一次使用先按「設定」填 Key 和員工名字。
- `/admin`：管理後台。上傳／刪除 PDF、查看 LOG、匯出 CSV。

## 部署步驟（GitHub + Vercel 免費版 + Neon 免費版）

1. 在 GitHub 建一個新的 repo，把這包檔案整包拖上去（`node_modules`、`.next` 不用）。
2. Vercel → **Add New → Project** → 選這個 repo → 直接 **Deploy**。第一次部署會成功，但還沒有資料庫。
3. 進入專案 → **Storage** → **Create Database** → 選 **Neon**（Serverless Postgres）→ 選 Free 方案 → 建好後按 **Connect Project** 連到這個專案。Vercel 會自動加上 `DATABASE_URL` 環境變數。
4. 專案 → **Settings → Environment Variables** → 新增 `ADMIN_PASSWORD`（後台密碼，自己設）。
5. **Deployments** → 最新一筆右邊「⋯」→ **Redeploy**，讓環境變數生效。
6. 範例檔在 `sample-pdfs/` 資料夾。打開 `https://你的網址/admin` → 輸入密碼 → 右上「API Key 設定」填兩組 Key → 上傳兩份 PDF：
   - 管理辦法 2026：等級選「正式辦法」，版本日期 2026-01-01
   - FAQ 2025：等級選「輔助說明／FAQ」，版本日期 2025-03-01
7. 打開首頁就可以問了。資料表在第一次呼叫 API 時自動建立，不用手動跑 SQL。

## 看 LOG

- **長期保存**：`/admin` →「查詢 LOG」分頁，點一列看完整回答、參考來源、備援原因；「匯出全部 CSV」可以用 Excel 開。
- **即時**：Vercel 專案 → **Logs**，搜尋 `leavebot_query`。免費版只保留約 1 小時，所以正式紀錄以 Neon 為準。
- 也可以在 Neon 主控台直接查：`SELECT * FROM query_logs ORDER BY created_at DESC;`

## 常見狀況

- **模型名稱錯誤（HTTP 404）**：到「設定」按「測試並載入清單」，從下拉選單挑一個現有模型。
- **Gemini 429**：免費版額度用完，系統會自動切到 OpenAI，LOG 會記「備援」。
- **更新文件**：在後台刪除舊的，再上傳新版。
- **換了 embedding 模型**：舊文件要刪掉重傳，因為新舊向量無法互相比對。
- **掃描版 PDF**：抓不到文字，要先做 OCR。

## 注意

- Gemini 免費版的輸入資料可能被 Google 用來改善產品，真實公司文件請改用付費方案。
- Vercel Hobby（免費版）限非商業用途。

'use client';

import { useState } from 'react';
import { saveSettings, clearKeys } from '@/lib/client/settings';
import { listOpenAIModels, listGeminiModels } from '@/lib/client/providers';

const EMPLOYEES = ['王小明（業務部）', '林美華（財務部）', '陳志豪（資訊部）', '張雅婷（人資部）', '李建宏（研發部）'];

export default function SettingsPanel({ settings, onChange, onClose, showEmployee = true }) {
  const [s, setS] = useState(settings);
  const [models, setModels] = useState({ openai: [], gemini: [] });
  const [msg, setMsg] = useState('');

  const set = (k, v) => setS((p) => ({ ...p, [k]: v }));

  async function loadModels(p) {
    setMsg('');
    try {
      const list = p === 'openai' ? await listOpenAIModels(s.openaiKey) : await listGeminiModels(s.geminiKey);
      setModels((m) => ({ ...m, [p]: list }));
      setMsg(`${p === 'openai' ? 'OpenAI' : 'Gemini'} 連線成功，共 ${list.length} 個模型可選`);
    } catch (e) {
      setMsg(`載入失敗：${e.message}`);
    }
  }

  function save() {
    saveSettings(s);
    onChange(s);
    onClose();
  }

  function wipe() {
    const n = clearKeys();
    setS((p) => ({ ...p, openaiKey: '', geminiKey: '' }));
    onChange({ ...s, openaiKey: '', geminiKey: '' });
    setMsg('已清除這個瀏覽器裡的兩組 Key');
    return n;
  }

  const modelField = (p, key, keyField) => (
    <div className="field">
      <label>{p === 'openai' ? 'OpenAI' : 'Gemini'} 對話模型</label>
      <div className="row" style={{ flexWrap: 'nowrap' }}>
        {models[p].length ? (
          <select value={s[key]} onChange={(e) => set(key, e.target.value)}>
            {!models[p].includes(s[key]) && <option value={s[key]}>{s[key]}</option>}
            {models[p].map((m) => <option key={m} value={m}>{m}</option>)}
          </select>
        ) : (
          <input value={s[key]} onChange={(e) => set(key, e.target.value.trim())} />
        )}
        <button className="small" disabled={!s[keyField]} onClick={() => loadModels(p)} style={{ whiteSpace: 'nowrap' }}>
          測試並載入清單
        </button>
      </div>
    </div>
  );

  return (
    <>
      <div className="drawer-bg" onClick={onClose} />
      <div className="drawer">
        <h2 style={{ marginTop: 0 }}>設定</h2>
        <p className="note">API Key 只存在這個瀏覽器（localStorage），不會上傳到伺服器，也不會寫進 LOG。換電腦或清除瀏覽器資料就要重新輸入。</p>

        {showEmployee && (
          <div className="field">
            <label>我是哪位員工（會記在 LOG）</label>
            <input list="emp-list" value={s.employee} placeholder="選擇或輸入名字" onChange={(e) => set('employee', e.target.value)} />
            <datalist id="emp-list">{EMPLOYEES.map((n) => <option key={n} value={n} />)}</datalist>
          </div>
        )}

        <div className="field">
          <label>Gemini API Key（免費版即可）</label>
          <input type="password" value={s.geminiKey} placeholder="AIza..." onChange={(e) => set('geminiKey', e.target.value.trim())} />
        </div>
        <div className="field">
          <label>OpenAI API Key</label>
          <input type="password" value={s.openaiKey} placeholder="sk-..." onChange={(e) => set('openaiKey', e.target.value.trim())} />
        </div>

        <div className="field">
          <label>主要使用（失敗時自動切到另一家）</label>
          <select value={s.primary} onChange={(e) => set('primary', e.target.value)}>
            <option value="gemini">Gemini 為主，OpenAI 備援</option>
            <option value="openai">OpenAI 為主，Gemini 備援</option>
          </select>
        </div>

        <div className="field">
          <label style={{ display: 'flex', gap: 8, alignItems: 'center', color: 'var(--ink)', fontSize: 14 }}>
            <input type="checkbox" checked={s.fast} onChange={(e) => set('fast', e.target.checked)} style={{ width: 'auto' }} />
            快速模式（降低模型思考，查規定通常不需要深度推理）
          </label>
        </div>

        {modelField('gemini', 'geminiModel', 'geminiKey')}
        {modelField('openai', 'openaiModel', 'openaiKey')}

        {msg && <p className={msg.includes('失敗') ? 'errbox' : 'note'}>{msg}</p>}

        <div className="row" style={{ marginTop: 16 }}>
          <button className="primary" onClick={save}>儲存</button>
          <button onClick={onClose}>取消</button>
          <button className="danger" onClick={wipe} style={{ marginLeft: 'auto' }}>清除 Key</button>
        </div>
      </div>
    </>
  );
}

'use client';

import { Fragment, useEffect, useState } from 'react';
import SettingsPanel from '../SettingsPanel';
import { loadSettings, TIER } from '@/lib/client/settings';
import { extractPdfPages } from '@/lib/client/pdf';
import { chunkPages, guessMeta } from '@/lib/client/chunk';
import { embedOpenAI, embedGemini, EMB } from '@/lib/client/providers';

const r5 = (v) => (v ? v.map((x) => Math.round(x * 1e5) / 1e5) : null);

export default function AdminPage() {
  const [pw, setPw] = useState('');
  const [authed, setAuthed] = useState(false);
  const [err, setErr] = useState('');
  const [settings, setSettings] = useState(null);
  const [open, setOpen] = useState(false);
  const [tab, setTab] = useState('docs');

  useEffect(() => {
    setSettings(loadSettings());
    const saved = sessionStorage.getItem('leavebot.admin') || '';
    if (saved) verify(saved);
  }, []);

  async function verify(p) {
    setErr('');
    const r = await fetch('/api/admin/verify', { method: 'POST', headers: { 'x-admin-password': p } });
    const j = await r.json().catch(() => ({}));
    if (r.ok) {
      setPw(p);
      setAuthed(true);
      sessionStorage.setItem('leavebot.admin', p);
    } else {
      setErr(j.error || '登入失敗');
      sessionStorage.removeItem('leavebot.admin');
    }
  }

  const api = (url, opts = {}) =>
    fetch(url, { ...opts, headers: { ...(opts.headers || {}), 'x-admin-password': pw, 'Content-Type': 'application/json' } });

  if (!settings) return null;

  if (!authed) {
    return (
      <div className="wrap" style={{ maxWidth: 420, paddingTop: 80 }}>
        <div className="card">
          <h2>管理後台登入</h2>
          <div className="field">
            <label>管理密碼（Vercel 環境變數 ADMIN_PASSWORD）</label>
            <input type="password" value={pw} onChange={(e) => setPw(e.target.value)} onKeyDown={(e) => e.key === 'Enter' && verify(pw)} />
          </div>
          {err && <p className="errbox">{err}</p>}
          <div className="row">
            <button className="primary" onClick={() => verify(pw)}>登入</button>
            <a href="/" className="muted">回問答頁</a>
          </div>
        </div>
      </div>
    );
  }

  return (
    <>
      <div className="topbar">
        <div>
          <h1>請假條例機器人・管理後台</h1>
          <div className="sub">上傳／刪除 PDF、查看查詢 LOG</div>
        </div>
        <div className="row">
          <a href="/" className="muted">回問答頁</a>
          <button onClick={() => setOpen(true)}>API Key 設定</button>
          <button onClick={() => { sessionStorage.removeItem('leavebot.admin'); setAuthed(false); setPw(''); }}>登出</button>
        </div>
      </div>
      <div className="wrap" style={{ maxWidth: 1100 }}>
        <div className="tabs">
          <button className={tab === 'docs' ? 'on' : ''} onClick={() => setTab('docs')}>知識庫文件</button>
          <button className={tab === 'logs' ? 'on' : ''} onClick={() => setTab('logs')}>查詢 LOG</button>
        </div>
        {tab === 'docs' ? <Docs api={api} settings={settings} /> : <Logs api={api} />}
      </div>
      {open && <SettingsPanel settings={settings} onChange={setSettings} onClose={() => setOpen(false)} showEmployee={false} />}
    </>
  );
}

function Docs({ api, settings }) {
  const [docs, setDocs] = useState([]);
  const [file, setFile] = useState(null);
  const [meta, setMeta] = useState({ name: '', tier: 'official', version_date: '' });
  const [lines, setLines] = useState([]);
  const [busy, setBusy] = useState(false);
  const [preview, setPreview] = useState(null);

  const say = (t) => setLines((l) => [...l, t]);

  async function refresh() {
    const r = await api('/api/admin/documents');
    const j = await r.json();
    if (r.ok) setDocs(j.documents);
    else say('讀取文件清單失敗：' + j.error);
  }
  useEffect(() => { refresh(); }, []);

  function pick(f) {
    setFile(f);
    setPreview(null);
    setLines([]);
    if (f) setMeta(guessMeta(f.name));
  }

  async function parseOnly() {
    if (!file) return;
    setBusy(true);
    setLines([]);
    try {
      say('解析 PDF 中…');
      const pages = await extractPdfPages(file);
      const res = chunkPages(pages);
      setPreview(res.chunks);
      say(`共 ${res.pages} 頁，切成 ${res.chunks.length} 段。請確認下方預覽。`);
      if (!pages.join('').trim()) say('⚠️ 這份 PDF 抓不到文字（可能是掃描圖檔），需要先做 OCR。');
      return res;
    } catch (e) {
      say('解析失敗：' + e.message);
    } finally {
      setBusy(false);
    }
  }

  async function upload() {
    if (!file) return;
    if (!settings.openaiKey && !settings.geminiKey) {
      say('⚠️ 沒有任何 API Key，只能建立關鍵字索引。建議先到「API Key 設定」填好兩組。');
    }
    setBusy(true);
    setLines([]);
    try {
      say('1/4 解析 PDF…');
      const pages = await extractPdfPages(file);
      const { chunks, pages: n } = chunkPages(pages);
      if (!chunks.length) throw new Error('沒有擷取到文字，可能是掃描圖檔');
      setPreview(chunks);
      say(`　共 ${n} 頁，切成 ${chunks.length} 段`);

      const texts = chunks.map((c) => `${meta.name}｜${c.label}\n${c.content}`);
      let eo = null, eg = null;
      if (settings.openaiKey) {
        say(`2/4 建立 OpenAI 索引（${EMB.openai.model}）…`);
        try { eo = await embedOpenAI(settings.openaiKey, texts); say('　OpenAI 索引完成'); }
        catch (e) { say('　⚠️ OpenAI 索引失敗：' + e.message); }
      } else say('2/4 略過 OpenAI（沒有 Key）');
      if (settings.geminiKey) {
        say(`3/4 建立 Gemini 索引（${EMB.gemini.model}）…`);
        try { eg = await embedGemini(settings.geminiKey, texts); say('　Gemini 索引完成'); }
        catch (e) { say('　⚠️ Gemini 索引失敗：' + e.message); }
      } else say('3/4 略過 Gemini（沒有 Key）');

      say('4/4 寫入資料庫…');
      const r = await api('/api/admin/documents', {
        method: 'POST',
        body: JSON.stringify({
          ...meta, pages: n,
          emb_openai_model: eo ? EMB.openai.model : null,
          emb_gemini_model: eg ? EMB.gemini.model : null,
          gemini_dim: eg ? EMB.gemini.dim : null,
        }),
      });
      const j = await r.json();
      if (!r.ok) throw new Error(j.error);
      const rows = chunks.map((c, i) => ({ ...c, emb_openai: r5(eo?.[i]), emb_gemini: r5(eg?.[i]) }));
      for (let i = 0; i < rows.length; i += 10) {
        const rr = await api(`/api/admin/documents/${j.id}/chunks`, { method: 'POST', body: JSON.stringify({ chunks: rows.slice(i, i + 10) }) });
        if (!rr.ok) throw new Error((await rr.json()).error);
        say(`　已寫入 ${Math.min(i + 10, rows.length)} / ${rows.length}`);
      }
      say(`✅ 完成：「${meta.name}」已加入知識庫${!eo && !eg ? '（僅關鍵字索引）' : ''}`);
      setFile(null);
      await refresh();
    } catch (e) {
      say('❌ 失敗：' + e.message + '（若文件清單出現「未完成」的項目，刪除後重新上傳即可）');
    } finally {
      setBusy(false);
    }
  }

  async function del(d) {
    if (!confirm(`確定刪除「${d.name}」？這份文件的所有切塊和索引都會一起刪除，無法復原。`)) return;
    const r = await api(`/api/admin/documents?id=${d.id}`, { method: 'DELETE' });
    if (!r.ok) alert('刪除失敗：' + (await r.json()).error);
    refresh();
  }

  return (
    <>
      <div className="card">
        <h2>上傳 PDF</h2>
        <p className="note">PDF 在你的瀏覽器裡解析、切塊、用你的 Key 建立兩家索引，只把「文字段落＋向量」存進資料庫，PDF 檔本身與 API Key 都不會上傳。</p>
        <div className="field">
          <input type="file" accept="application/pdf" onChange={(e) => pick(e.target.files?.[0] || null)} />
        </div>
        {file && (
          <>
            <div className="grid2">
              <div className="field">
                <label>文件名稱（回答時會引用）</label>
                <input value={meta.name} onChange={(e) => setMeta({ ...meta, name: e.target.value })} />
              </div>
              <div className="grid2">
                <div className="field">
                  <label>文件等級</label>
                  <select value={meta.tier} onChange={(e) => setMeta({ ...meta, tier: e.target.value })}>
                    {Object.entries(TIER).map(([k, v]) => <option key={k} value={k}>{v.rank}. {v.label}</option>)}
                  </select>
                </div>
                <div className="field">
                  <label>版本日期</label>
                  <input type="date" value={meta.version_date} onChange={(e) => setMeta({ ...meta, version_date: e.target.value })} />
                </div>
              </div>
            </div>
            <p className="muted">文件說法衝突時：等級高的優先；同等級看版本日期，新的優先。</p>
            <div className="row">
              <button onClick={parseOnly} disabled={busy}>先預覽切塊</button>
              <button className="primary" onClick={upload} disabled={busy || !meta.name}>解析並加入知識庫</button>
              <span className="muted">
                索引：{settings.openaiKey ? 'OpenAI ✓' : 'OpenAI ✗'}・{settings.geminiKey ? 'Gemini ✓' : 'Gemini ✗'}
              </span>
            </div>
          </>
        )}
        {lines.length > 0 && <div className="logline" style={{ marginTop: 12 }}>{lines.join('\n')}</div>}
        {preview && (
          <details style={{ marginTop: 10 }}>
            <summary>切塊預覽（{preview.length} 段）</summary>
            {preview.map((c) => (
              <div key={c.ord} className="src">
                <b>#{c.ord + 1} {c.label}</b> <span className="muted">（第{c.page_from}{c.page_to !== c.page_from ? `-${c.page_to}` : ''}頁，{c.content.length} 字）</span>
                <div style={{ whiteSpace: 'pre-wrap' }}>{c.content}</div>
              </div>
            ))}
          </details>
        )}
      </div>

      <div className="card">
        <div className="row" style={{ justifyContent: 'space-between', marginBottom: 10 }}>
          <h2 style={{ margin: 0 }}>知識庫文件（{docs.length}）</h2>
          <button className="small" onClick={refresh}>重新整理</button>
        </div>
        {docs.length === 0 ? (
          <p className="muted">還沒有文件，請先上傳。</p>
        ) : (
          <table>
            <thead>
              <tr><th>文件</th><th>等級</th><th>版本日期</th><th>頁/段</th><th>索引</th><th>上傳時間</th><th></th></tr>
            </thead>
            <tbody>
              {docs.map((d) => (
                <tr key={d.id}>
                  <td>{d.name}{d.chunk_count === 0 && <span className="pill warn">未完成</span>}</td>
                  <td>{TIER[d.tier]?.label}</td>
                  <td>{d.version_date || '—'}</td>
                  <td>{d.pages} / {d.chunk_count}</td>
                  <td>
                    <span className={`pill ${d.n_openai ? 'ok' : ''}`}>OpenAI {d.n_openai ? '✓' : '✗'}</span>
                    <span className={`pill ${d.n_gemini ? 'ok' : ''}`}>Gemini {d.n_gemini ? '✓' : '✗'}</span>
                  </td>
                  <td>{d.created_at}</td>
                  <td><button className="small danger" onClick={() => del(d)}>刪除</button></td>
                </tr>
              ))}
            </tbody>
          </table>
        )}
        <p className="muted" style={{ marginTop: 10 }}>要更新某份文件：先刪除舊的，再上傳新版。範疇不變，加減文件都不用改程式。</p>
      </div>
    </>
  );
}

function Logs({ api }) {
  const [data, setData] = useState({ total: 0, logs: [] });
  const [err, setErr] = useState('');
  const [open, setOpen] = useState(null);

  async function load() {
    setErr('');
    const r = await api('/api/admin/logs?limit=300');
    const j = await r.json();
    if (r.ok) setData(j);
    else setErr(j.error);
  }
  useEffect(() => { load(); }, []);

  async function csv() {
    const r = await api('/api/admin/logs?format=csv');
    if (!r.ok) return alert('匯出失敗');
    const blob = await r.blob();
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `leavebot-logs-${new Date().toISOString().slice(0, 10)}.csv`;
    a.click();
    URL.revokeObjectURL(a.href);
  }

  const L = data.logs;
  const fb = L.filter((l) => l.fallback).length;
  const errs = L.filter((l) => l.error).length;
  const avg = L.length ? Math.round(L.reduce((s, l) => s + (l.latency_ms || 0), 0) / L.length / 100) / 10 : 0;
  const sec = (v) => (v == null ? '—' : (v / 1000).toFixed(1) + 's');
  const byProv = ['gemini', 'openai'].map((p) => {
    const rows = L.filter((l) => l.provider_used === p && l.timings);
    const mean = (k) => {
      const v = rows.map((r) => r.timings[k]).filter((x) => typeof x === 'number');
      return v.length ? v.reduce((a, b) => a + b, 0) / v.length : null;
    };
    return { p, n: rows.length, first: mean('firstToken'), gen: mean('generate'), total: mean('total') };
  }).filter((x) => x.n);

  return (
    <div className="card">
      <div className="row" style={{ justifyContent: 'space-between', marginBottom: 10 }}>
        <h2 style={{ margin: 0 }}>查詢 LOG（共 {data.total} 筆，顯示最近 {L.length} 筆）</h2>
        <div className="row">
          <button className="small" onClick={load}>重新整理</button>
          <button className="small primary" onClick={csv}>匯出全部 CSV</button>
        </div>
      </div>
      <p className="muted">
        備援切換 {fb} 次・錯誤 {errs} 次・平均耗時 {avg} 秒。LOG 長期存在 Neon；Vercel 的 Logs 頁面也能看到即時紀錄（搜尋 leavebot_query）。
      </p>
      {byProv.length > 0 && (
        <table style={{ marginBottom: 14, maxWidth: 560 }}>
          <thead><tr><th>模型供應商</th><th>次數</th><th>平均首字</th><th>平均生成</th><th>平均總計</th></tr></thead>
          <tbody>
            {byProv.map((x) => (
              <tr key={x.p}><td>{x.p === 'gemini' ? 'Gemini' : 'OpenAI'}</td><td>{x.n}</td><td>{sec(x.first)}</td><td>{sec(x.gen)}</td><td>{sec(x.total)}</td></tr>
            ))}
          </tbody>
        </table>
      )}
      {err && <p className="errbox">{err}</p>}
      <table>
        <thead>
          <tr><th>時間</th><th>員工</th><th>問題</th><th>模型</th><th>檢索</th><th>耗時</th><th>狀態</th></tr>
        </thead>
        <tbody>
          {L.map((l) => (
            <Fragment key={l.id}>
              <tr onClick={() => setOpen(open === l.id ? null : l.id)} style={{ cursor: 'pointer' }}>
                <td style={{ whiteSpace: 'nowrap' }}>{l.time}</td>
                <td>{l.employee}</td>
                <td>{l.question}</td>
                <td>{l.provider_used ? `${l.provider_used} · ${l.chat_model}` : '—'}</td>
                <td>{l.retrieval_mode || '—'}</td>
                <td style={{ whiteSpace: 'nowrap' }}>
                  {sec(l.latency_ms)}
                  {l.timings && <div className="muted">首字 {sec(l.timings.firstToken)}・向量 {sec(l.timings.embed)}</div>}
                </td>
                <td>
                  {l.error ? <span className="pill warn">錯誤</span> : <span className="pill ok">成功</span>}
                  {l.fallback && <span className="pill warn">備援</span>}
                </td>
              </tr>
              {open === l.id && (
                <tr>
                  <td colSpan={7} style={{ background: '#fafbfc' }}>
                    {l.timings && (
                      <p className="muted">
                        分段耗時：向量 {sec(l.timings.embed)}・檢索 {l.timings.search ?? '—'}ms・首字 {sec(l.timings.firstToken)}・生成 {sec(l.timings.generate)}・總計 {sec(l.timings.total)}（思考設定：{l.timings.thinking || '—'}）
                      </p>
                    )}
                    {l.fallback_reason && <p className="warnbox">備援原因：{l.fallback_reason}</p>}
                    {l.error && <p className="errbox" style={{ whiteSpace: 'pre-wrap' }}>{l.error}</p>}
                    {l.answer && <div style={{ whiteSpace: 'pre-wrap', marginBottom: 8 }}>{l.answer}</div>}
                    <div className="muted">
                      參考來源：{(l.sources || []).map((s) => `${s.doc} p.${s.page} ${s.label}（${s.score}）`).join('｜') || '無'}
                    </div>
                  </td>
                </tr>
              )}
            </Fragment>
          ))}
        </tbody>
      </table>
    </div>
  );
}

'use client';

import { useEffect, useRef, useState } from 'react';
import SettingsPanel from './SettingsPanel';
import { loadSettings, saveSettings, sessionId, TIER } from '@/lib/client/settings';
import { embedQuery, chat, NAME, pickModel, isModelGone } from '@/lib/client/providers';
import { prepareKB, search, buildContext, systemPrompt, pageText } from '@/lib/client/retrieve';

const SAMPLES = ['特休今年沒休完怎麼辦？', '補休多久之內要用完？', '事假要多早申請？', '平日加班 3 小時，加班費怎麼算？', '參加員工旅遊要請假嗎？'];

function esc(s) {
  return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
}

// 簡易 Markdown：粗體、標題、條列、差異提醒醒目標示
function md(text) {
  const lines = esc(text).split('\n');
  let html = '';
  let list = null;
  const close = () => { if (list) { html += `</${list}>`; list = null; } };
  for (let raw of lines) {
    let l = raw.replace(/\*\*(.+?)\*\*/g, '<b>$1</b>');
    if (/^\s*[-*•]\s+/.test(l)) {
      if (list !== 'ul') { close(); html += '<ul>'; list = 'ul'; }
      html += `<li>${l.replace(/^\s*[-*•]\s+/, '')}</li>`;
    } else if (/^\s*\d+[.、]\s+/.test(l)) {
      if (list !== 'ol') { close(); html += '<ol>'; list = 'ol'; }
      html += `<li>${l.replace(/^\s*\d+[.、]\s+/, '')}</li>`;
    } else {
      close();
      if (!l.trim()) continue;
      if (l.includes('⚠️')) html += `<div class="warnline">${l.replace(/^#+\s*/, '')}</div>`;
      else if (/^#{1,4}\s/.test(l)) html += `<h3>${l.replace(/^#+\s*/, '')}</h3>`;
      else html += `<p>${l}</p>`;
    }
  }
  close();
  return html;
}

export default function ChatPage() {
  const [settings, setSettings] = useState(null);
  const [open, setOpen] = useState(false);
  const [kb, setKb] = useState(null);
  const [kbErr, setKbErr] = useState('');
  const [msgs, setMsgs] = useState([]);
  const [input, setInput] = useState('');
  const [busy, setBusy] = useState(false);
  const [stage, setStage] = useState('');
  const endRef = useRef(null);

  useEffect(() => {
    const s = loadSettings();
    setSettings(s);
    if (!s.geminiKey && !s.openaiKey) setOpen(true);
    loadKB();
  }, []);

  useEffect(() => { endRef.current?.scrollIntoView({ behavior: 'smooth' }); }, [msgs, busy]);

  async function loadKB() {
    setKbErr('');
    try {
      const r = await fetch('/api/kb', { cache: 'no-store' });
      const j = await r.json();
      if (!r.ok) throw new Error(j.error || r.statusText);
      setKb(prepareKB(j));
    } catch (e) {
      setKbErr('知識庫載入失敗：' + e.message);
    }
  }

  async function ask(qText) {
    const q = (qText ?? input).trim();
    if (!q || busy || !settings) return;
    setInput('');
    const history = msgs.filter((m) => !m.error && !m.streaming).slice(-4).map((m) => ({ role: m.role, content: m.content }));
    const botId = Date.now() + Math.random();
    setMsgs((m) => [...m, { role: 'user', content: q }]);
    setBusy(true);

    const cur = { ...settings };
    const t0 = performance.now();
    const ms = (a, b) => Math.round(b - a);
    const timings = {};
    const keyOf = (p) => (p === 'openai' ? cur.openaiKey : cur.geminiKey);
    const order = [cur.primary, cur.primary === 'gemini' ? 'openai' : 'gemini'].filter((p) => keyOf(p));
    const log = {
      sessionId: sessionId(),
      employee: cur.employee || '未填寫',
      question: q,
      primaryProvider: cur.primary,
      fallback: false,
      fallbackReason: null,
      error: null,
    };
    const reasons = [];
    const notes = [];
    const patchBot = (patch) => setMsgs((m) => m.map((x) => (x.id === botId ? { ...x, ...patch } : x)));

    try {
      if (!order.length) throw new Error('還沒有設定 API Key，請按右上角「設定」');
      if (!kb || !kb.chunks.length) throw new Error('知識庫目前沒有文件，請管理者到後台上傳 PDF');

      // 1) 問題轉向量（問題太短時帶上前一題，讓追問也找得到）
      setStage('搜尋相關條文…');
      const prevQ = [...msgs].reverse().find((m) => m.role === 'user')?.content;
      const rq = q.length < 8 && prevQ ? `${prevQ} ${q}` : q;
      let qvec = null, embProvider = null;
      const tE = performance.now();
      for (const p of order) {
        if (!kb.has[p]) continue;
        try {
          qvec = await embedQuery(p, keyOf(p), rq);
          embProvider = p;
          break;
        } catch (e) {
          reasons.push(`${NAME[p]} 向量失敗：${e.message}`);
        }
      }
      timings.embed = ms(tE, performance.now());

      // 2) 檢索
      const tS = performance.now();
      const hits = search(kb, rq, qvec, embProvider);
      timings.search = ms(tS, performance.now());
      const mode = embProvider ? `向量(${NAME[embProvider]})+關鍵字` : '僅關鍵字';
      log.retrievalMode = mode;
      log.sources = hits.map((h) => ({ doc: h.c.doc.name, tier: h.c.doc.tier, page: h.c.page_from, label: h.c.label, score: Math.round(h.score * 1000) / 1000 }));

      // 3) 生成（串流）：主要供應商失敗就換另一家；模型下架就自動換一個可用的
      const sys = systemPrompt(kb.documents);
      const userMsg = hits.length
        ? `參考資料：\n${buildContext(hits)}\n\n同仁的問題：${q}`
        : `參考資料：（沒有找到相關段落）\n\n同仁的問題：${q}`;
      const convo = [...history, { role: 'user', content: userMsg }];
      let result = null, used = null, model = null, tFirst = null, tG = null;
      setMsgs((m) => [...m, { id: botId, role: 'assistant', content: '', streaming: true }]);

      for (const p of order) {
        const mKey = p === 'openai' ? 'openaiModel' : 'geminiModel';
        let m = cur[mKey];
        for (let attempt = 0; attempt < 2 && !result; attempt++) {
          setStage(`${NAME[p]}（${m}）回答中…`);
          tG = performance.now();
          tFirst = null;
          patchBot({ content: '' });
          try {
            result = await chat(p, keyOf(p), m, sys, convo, {
              fast: cur.fast !== false,
              onFirstToken: () => { tFirst = performance.now(); setStage(''); },
              onDelta: (t) => patchBot({ content: t }),
            });
            used = p;
            model = m;
          } catch (e) {
            reasons.push(`${NAME[p]}(${m}) 失敗：${e.message}`);
            if (attempt === 0 && isModelGone(e)) {
              try {
                const nm = await pickModel(p, keyOf(p));
                if (nm && nm !== m) {
                  notes.push(`${NAME[p]} 模型 ${m} 已無法使用，已自動改用 ${nm} 並存入設定`);
                  m = nm;
                  cur[mKey] = nm;
                  saveSettings(cur);
                  setSettings({ ...cur });
                  continue;
                }
              } catch {}
            }
            break;
          }
        }
        if (result) break;
      }
      if (!result) throw new Error('兩家模型都無法回答：\n' + reasons.join('\n'));

      const tEnd = performance.now();
      timings.firstToken = tFirst ? ms(tG, tFirst) : null;
      timings.generate = ms(tG, tEnd);
      timings.total = ms(t0, tEnd);
      timings.thinking = result.thinking;

      log.providerUsed = used;
      log.chatModel = model;
      log.fallback = used !== cur.primary;
      log.fallbackReason = reasons.length ? reasons.join('；') : null;
      log.answer = result.text;
      log.latencyMs = timings.total;
      log.timings = timings;

      patchBot({
        content: result.text,
        streaming: false,
        meta: { used, model, mode, fallback: log.fallback, reasons: [...notes, ...reasons], ms: timings.total, timings, hits },
      });
    } catch (e) {
      log.error = e.message;
      log.fallbackReason = reasons.join('；') || null;
      log.latencyMs = ms(t0, performance.now());
      log.timings = timings;
      setMsgs((m) => [...m.filter((x) => x.id !== botId), { role: 'assistant', content: e.message, error: true }]);
    } finally {
      setBusy(false);
      setStage('');
      fetch('/api/log', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(log), keepalive: true }).catch(() => {});
    }
  }

  if (!settings) return null;
  const hasKey = settings.geminiKey || settings.openaiKey;

  return (
    <>
      <div className="topbar">
        <div>
          <h1>請假條例機器人</h1>
          <div className="sub">
            {kb ? `知識庫 ${kb.documents.length} 份文件・${kb.chunks.length} 段` : kbErr ? '知識庫載入失敗' : '載入知識庫…'}
            {settings.employee && `・${settings.employee}`}
          </div>
        </div>
        <div className="row">
          <a href="/admin" className="muted">管理後台</a>
          <button onClick={() => setOpen(true)}>設定{!hasKey && ' ⚠️'}</button>
        </div>
      </div>

      <div className="wrap">
        {kbErr && <p className="errbox">{kbErr} <button className="small" onClick={loadKB}>重試</button></p>}
        {kb && kb.documents.length > 0 && (
          <div className="card">
            <div className="muted" style={{ marginBottom: 6 }}>目前依據的文件（權威順序由上到下）</div>
            {[...kb.documents]
              .sort((a, b) => (TIER[a.tier]?.rank || 9) - (TIER[b.tier]?.rank || 9) || String(b.version_date).localeCompare(String(a.version_date)))
              .map((d) => (
                <div key={d.id} style={{ fontSize: 14 }}>
                  <span className={`pill ${d.tier === 'official' ? 'ok' : ''}`}>{TIER[d.tier]?.label}</span>
                  {d.name} <span className="muted">（{d.version_date || '未標示日期'}）</span>
                </div>
              ))}
          </div>
        )}

        {msgs.length === 0 && (
          <>
            <p className="muted">試試看這些問題：</p>
            <div className="chips">{SAMPLES.map((s) => <button key={s} onClick={() => ask(s)} disabled={busy}>{s}</button>)}</div>
          </>
        )}

        <div className="msgs">
          {msgs.map((m, i) =>
            m.role === 'user' ? (
              <div key={i} className="msg user">{m.content}</div>
            ) : m.streaming ? (
              <div key={i} className="msg bot">
                {m.content ? <div className="md" dangerouslySetInnerHTML={{ __html: md(m.content) }} /> : <span className="typing">{stage || '思考中…'}</span>}
              </div>
            ) : m.error ? (
              <div key={i} className="msg bot errbox" style={{ whiteSpace: 'pre-wrap' }}>{m.content}</div>
            ) : (
              <div key={i} className="msg bot">
                <div className="md" dangerouslySetInnerHTML={{ __html: md(m.content) }} />
                <div className="meta">
                  <span className="pill ok">{NAME[m.meta.used]} · {m.meta.model}</span>
                  {m.meta.fallback && <span className="pill warn">已切換備援</span>}
                  <span className="pill">檢索：{m.meta.mode}</span>
                  <span className="pill">總計 {(m.meta.ms / 1000).toFixed(1)} 秒</span>
                  {m.meta.timings && (
                    <span className="pill">
                      向量 {(m.meta.timings.embed / 1000).toFixed(1)}s・檢索 {m.meta.timings.search}ms・
                      {m.meta.timings.firstToken != null && `首字 ${(m.meta.timings.firstToken / 1000).toFixed(1)}s・`}
                      生成 {(m.meta.timings.generate / 1000).toFixed(1)}s
                    </span>
                  )}
                  {m.meta.reasons.length > 0 && <div style={{ marginTop: 4, color: 'var(--warn)' }}>{m.meta.reasons.join('；')}</div>}
                  <details style={{ marginTop: 6 }}>
                    <summary>參考來源（{m.meta.hits.length} 段）</summary>
                    {m.meta.hits.map((h, k) => (
                      <div key={k} className="src">
                        <b>{h.c.doc.name}</b>・{pageText(h.c)}・{h.c.label}
                        <span className="muted">（相關度 {h.score.toFixed(2)}）</span>
                        <div style={{ marginTop: 4, whiteSpace: 'pre-wrap' }}>{h.c.content}</div>
                      </div>
                    ))}
                  </details>
                </div>
              </div>
            )
          )}
          {busy && !msgs.some((m) => m.streaming) && <div className="typing">{stage || '思考中…'}</div>}
          <div ref={endRef} />
        </div>
      </div>

      <div className="composer">
        <div className="inner">
          <textarea
            value={input}
            placeholder="輸入你的請假或加班問題，Enter 送出（Shift+Enter 換行）"
            onChange={(e) => setInput(e.target.value)}
            onKeyDown={(e) => {
              if (e.key === 'Enter' && !e.shiftKey && !e.nativeEvent.isComposing) {
                e.preventDefault();
                ask();
              }
            }}
          />
          <button className="primary" onClick={() => ask()} disabled={busy || !input.trim()}>送出</button>
        </div>
      </div>

      {open && <SettingsPanel settings={settings} onChange={setSettings} onClose={() => setOpen(false)} />}
    </>
  );
}

:root {
  --bg: #f4f6f8;
  --card: #ffffff;
  --ink: #1d2733;
  --muted: #6b7785;
  --line: #e2e7ec;
  --brand: #0f766e;
  --brand-soft: #e6f4f2;
  --warn: #b45309;
  --warn-soft: #fff7ed;
  --err: #b91c1c;
  --err-soft: #fef2f2;
}
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  font-family: system-ui, -apple-system, "Segoe UI", "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", sans-serif;
  background: var(--bg);
  color: var(--ink);
  font-size: 15px;
  line-height: 1.6;
}
a { color: var(--brand); }
button {
  font: inherit;
  cursor: pointer;
  border: 1px solid var(--line);
  background: var(--card);
  color: var(--ink);
  padding: 7px 14px;
  border-radius: 8px;
}
button:hover:not(:disabled) { border-color: var(--brand); }
button:disabled { opacity: .5; cursor: not-allowed; }
button.primary { background: var(--brand); border-color: var(--brand); color: #fff; }
button.danger { color: var(--err); }
button.small { padding: 3px 10px; font-size: 13px; }
input, select, textarea {
  font: inherit;
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 8px 10px;
  background: #fff;
  color: var(--ink);
  width: 100%;
}
input:focus, select:focus, textarea:focus { outline: 2px solid var(--brand-soft); border-color: var(--brand); }
label { display: block; font-size: 13px; color: var(--muted); margin-bottom: 4px; }

.topbar {
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding: 12px 20px; background: var(--card); border-bottom: 1px solid var(--line);
  position: sticky; top: 0; z-index: 5;
}
.topbar h1 { font-size: 18px; margin: 0; }
.topbar .sub { color: var(--muted); font-size: 13px; }
.row { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; }
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
@media (max-width: 720px) { .grid2 { grid-template-columns: 1fr; } }

.wrap { max-width: 920px; margin: 0 auto; padding: 18px 16px 140px; }
.card { background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 16px; margin-bottom: 14px; }
.card h2 { font-size: 16px; margin: 0 0 12px; }
.muted { color: var(--muted); font-size: 13px; }
.note { background: var(--brand-soft); border-radius: 8px; padding: 8px 12px; font-size: 13px; }
.warnbox { background: var(--warn-soft); color: var(--warn); border-radius: 8px; padding: 8px 12px; font-size: 13px; }
.errbox { background: var(--err-soft); color: var(--err); border-radius: 8px; padding: 8px 12px; font-size: 13px; }
.pill { display: inline-block; font-size: 12px; padding: 1px 8px; border-radius: 99px; background: #eef1f4; color: var(--muted); margin-right: 4px; }
.pill.ok { background: var(--brand-soft); color: var(--brand); }
.pill.warn { background: var(--warn-soft); color: var(--warn); }

.msgs { display: flex; flex-direction: column; gap: 14px; }
.msg { max-width: 88%; padding: 12px 14px; border-radius: 12px; }
.msg.user { align-self: flex-end; background: var(--brand); color: #fff; border-bottom-right-radius: 4px; white-space: pre-wrap; }
.msg.bot { align-self: flex-start; background: var(--card); border: 1px solid var(--line); border-bottom-left-radius: 4px; }
.msg.bot .md p { margin: 0 0 8px; }
.msg.bot .md ul, .msg.bot .md ol { margin: 0 0 8px; padding-left: 22px; }
.msg.bot .md h3 { font-size: 15px; margin: 10px 0 6px; }
.msg.bot .md .warnline { background: var(--warn-soft); color: var(--warn); padding: 6px 10px; border-radius: 6px; font-weight: 600; margin: 10px 0 6px; }
.meta { margin-top: 10px; padding-top: 8px; border-top: 1px dashed var(--line); font-size: 12px; color: var(--muted); }
details summary { cursor: pointer; }
.src { font-size: 12px; background: #f8fafb; border: 1px solid var(--line); border-radius: 8px; padding: 6px 10px; margin-top: 6px; }
.src b { color: var(--ink); }

.composer {
  position: fixed; left: 0; right: 0; bottom: 0; background: var(--card); border-top: 1px solid var(--line); padding: 12px 16px;
}
.composer .inner { max-width: 920px; margin: 0 auto; display: flex; gap: 10px; }
.composer textarea { resize: none; height: 46px; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
.chips button { border-radius: 99px; font-size: 13px; background: var(--brand-soft); border-color: transparent; color: var(--brand); }

.drawer-bg { position: fixed; inset: 0; background: rgba(15, 23, 32, .35); z-index: 20; }
.drawer { position: fixed; right: 0; top: 0; bottom: 0; width: min(440px, 100%); background: var(--card); z-index: 21; padding: 18px; overflow-y: auto; box-shadow: -8px 0 24px rgba(0,0,0,.08); }
.field { margin-bottom: 12px; }

table { width: 100%; border-collapse: collapse; font-size: 13px; }
th, td { text-align: left; padding: 7px 8px; border-bottom: 1px solid var(--line); vertical-align: top; }
th { color: var(--muted); font-weight: 600; background: #f8fafb; }
.logline { font-family: ui-monospace, Consolas, monospace; font-size: 12px; background: #0f1720; color: #cfe3df; border-radius: 8px; padding: 10px; max-height: 220px; overflow-y: auto; white-space: pre-wrap; }
.tabs { display: flex; gap: 6px; margin-bottom: 14px; }
.tabs button.on { background: var(--brand); color: #fff; border-color: var(--brand); }
.typing { color: var(--muted); font-size: 13px; }

import { sql, ready, json, cut } from '@/lib/db';

export const dynamic = 'force-dynamic';

// 每次查詢寫一筆：同時寫進 Neon（長期保存）和 Vercel Runtime Logs（即時查看）
// 注意：這裡永遠不會收到 API Key
export async function POST(req) {
  let b;
  try {
    b = await req.json();
  } catch {
    return json({ ok: false, error: 'bad json' }, 400);
  }
  const row = {
    session_id: cut(b.sessionId, 80),
    employee: cut(b.employee, 80),
    question: cut(b.question, 2000),
    primary_provider: cut(b.primaryProvider, 20),
    provider_used: cut(b.providerUsed, 20),
    chat_model: cut(b.chatModel, 80),
    fallback: !!b.fallback,
    fallback_reason: cut(b.fallbackReason, 500),
    retrieval_mode: cut(b.retrievalMode, 80),
    sources: Array.isArray(b.sources) ? b.sources.slice(0, 12) : [],
    answer: cut(b.answer, 8000),
    latency_ms: Number.isFinite(b.latencyMs) ? Math.round(b.latencyMs) : null,
    error: cut(b.error, 1000),
    user_agent: cut(req.headers.get('user-agent'), 300),
    timings: b.timings && typeof b.timings === 'object' ? b.timings : null,
  };

  console.log(JSON.stringify({ type: 'leavebot_query', ...row, answer: cut(row.answer, 300) }));

  try {
    await ready();
    const q = sql();
    const r = await q`INSERT INTO query_logs
      (session_id, employee, question, primary_provider, provider_used, chat_model, fallback,
       fallback_reason, retrieval_mode, sources, answer, latency_ms, error, user_agent, timings)
      VALUES (${row.session_id}, ${row.employee}, ${row.question}, ${row.primary_provider},
       ${row.provider_used}, ${row.chat_model}, ${row.fallback}, ${row.fallback_reason},
       ${row.retrieval_mode}, ${JSON.stringify(row.sources)}::jsonb, ${row.answer},
       ${row.latency_ms}, ${row.error}, ${row.user_agent},
       ${row.timings ? JSON.stringify(row.timings) : null}::jsonb)
      RETURNING id`;
    return json({ ok: true, id: r[0].id });
  } catch (e) {
    console.error('leavebot_log_db_error', e.message);
    return json({ ok: false, error: e.message });
  }
}

import { sql, ready, isAdmin, json } from '@/lib/db';

export const dynamic = 'force-dynamic';

function csvCell(v) {
  if (v == null) return '';
  const s = typeof v === 'string' ? v : JSON.stringify(v);
  return /[",\n\r]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
}

export async function GET(req) {
  if (!isAdmin(req)) return json({ error: 'unauthorized' }, 401);
  try {
    const u = new URL(req.url);
    const format = u.searchParams.get('format');
    const limit = Math.min(Math.max(Number(u.searchParams.get('limit')) || 200, 1), format === 'csv' ? 20000 : 1000);
    await ready();
    const q = sql();
    const rows = await q`SELECT id,
      to_char(created_at AT TIME ZONE 'Asia/Taipei','YYYY-MM-DD HH24:MI:SS') AS time,
      session_id, employee, question, primary_provider, provider_used, chat_model, fallback,
      fallback_reason, retrieval_mode, sources, answer, latency_ms, error, timings
      FROM query_logs ORDER BY created_at DESC LIMIT ${limit}`;
    const total = (await q`SELECT count(*)::int AS n FROM query_logs`)[0].n;

    if (format === 'csv') {
      const head = ['時間(台北)', '員工', '問題', '主要供應商', '實際使用', '模型', '是否備援', '備援原因', '檢索方式', '參考來源', '回答', '耗時ms', '向量ms', '檢索ms', '首字ms', '生成ms', '思考設定', '錯誤', 'Session'];
      const lines = [head.join(',')];
      for (const r of rows) {
        const src = (r.sources || []).map((s) => `${s.doc} p.${s.page} ${s.label || ''}`.trim()).join(' | ');
        lines.push([r.time, r.employee, r.question, r.primary_provider, r.provider_used, r.chat_model,
          r.fallback ? '是' : '否', r.fallback_reason, r.retrieval_mode, src, r.answer, r.latency_ms, r.timings?.embed, r.timings?.search, r.timings?.firstToken, r.timings?.generate, r.timings?.thinking, r.error, r.session_id]
          .map(csvCell).join(','));
      }
      return new Response('\uFEFF' + lines.join('\r\n'), {
        headers: {
          'Content-Type': 'text/csv; charset=utf-8',
          'Content-Disposition': 'attachment; filename="leavebot-logs.csv"',
          'Cache-Control': 'no-store',
        },
      });
    }
    return json({ total, logs: rows });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

import { isAdmin, json } from '@/lib/db';

export const dynamic = 'force-dynamic';

export async function POST(req) {
  if (!process.env.ADMIN_PASSWORD) {
    return json({ ok: false, error: '尚未在 Vercel 設定 ADMIN_PASSWORD 環境變數' }, 500);
  }
  return isAdmin(req) ? json({ ok: true }) : json({ ok: false, error: '密碼錯誤' }, 401);
}

import { sql, ready, isAdmin, json, cut } from '@/lib/db';

export const dynamic = 'force-dynamic';

function vec(v) {
  return Array.isArray(v) && v.length > 0 && v.every((x) => typeof x === 'number') ? JSON.stringify(v) : null;
}

// 後台：分批寫入切塊（避免單次請求超過 Vercel 4.5MB 上限）
export async function POST(req, { params }) {
  if (!isAdmin(req)) return json({ error: 'unauthorized' }, 401);
  try {
    const { id } = await params;
    const docId = Number(id);
    const b = await req.json();
    const list = Array.isArray(b.chunks) ? b.chunks.slice(0, 50) : [];
    await ready();
    const q = sql();
    for (const c of list) {
      await q`INSERT INTO chunks (doc_id, ord, page_from, page_to, label, content, emb_openai, emb_gemini)
        VALUES (${docId}, ${c.ord}, ${c.page_from || null}, ${c.page_to || null}, ${cut(c.label, 120)},
                ${cut(c.content, 6000)}, ${vec(c.emb_openai)}::jsonb, ${vec(c.emb_gemini)}::jsonb)`;
    }
    await q`UPDATE documents SET chunk_count = (SELECT count(*) FROM chunks WHERE doc_id=${docId}) WHERE id=${docId}`;
    return json({ ok: true, inserted: list.length });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

import { sql, ready, isAdmin, json, cut } from '@/lib/db';

export const dynamic = 'force-dynamic';

const TIERS = ['official', 'notice', 'faq'];

// 後台：文件清單（含未完成上傳的）
export async function GET(req) {
  if (!isAdmin(req)) return json({ error: 'unauthorized' }, 401);
  try {
    await ready();
    const q = sql();
    const rows = await q`SELECT d.id, d.name, d.tier, to_char(d.version_date,'YYYY-MM-DD') AS version_date,
      d.pages, d.chunk_count, d.emb_openai_model, d.emb_gemini_model,
      to_char(d.created_at AT TIME ZONE 'Asia/Taipei','YYYY-MM-DD HH24:MI') AS created_at,
      (SELECT count(*) FROM chunks c WHERE c.doc_id=d.id AND c.emb_openai IS NOT NULL)::int AS n_openai,
      (SELECT count(*) FROM chunks c WHERE c.doc_id=d.id AND c.emb_gemini IS NOT NULL)::int AS n_gemini
      FROM documents d ORDER BY d.id`;
    return json({ documents: rows });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

// 後台：建立文件（之後再分批送切塊）
export async function POST(req) {
  if (!isAdmin(req)) return json({ error: 'unauthorized' }, 401);
  try {
    const b = await req.json();
    const name = cut(b.name, 200);
    if (!name) return json({ error: '缺少文件名稱' }, 400);
    const tier = TIERS.includes(b.tier) ? b.tier : 'official';
    const vd = /^\d{4}-\d{2}-\d{2}$/.test(b.version_date || '') ? b.version_date : null;
    await ready();
    const q = sql();
    const r = await q`INSERT INTO documents (name, tier, version_date, pages, emb_openai_model, emb_gemini_model, gemini_dim)
      VALUES (${name}, ${tier}, ${vd}, ${b.pages || null}, ${cut(b.emb_openai_model, 80)},
              ${cut(b.emb_gemini_model, 80)}, ${b.gemini_dim || null})
      RETURNING id`;
    return json({ id: r[0].id });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

// 後台：刪除文件（切塊一併刪除）
export async function DELETE(req) {
  if (!isAdmin(req)) return json({ error: 'unauthorized' }, 401);
  try {
    const id = Number(new URL(req.url).searchParams.get('id'));
    if (!id) return json({ error: '缺少 id' }, 400);
    await ready();
    const q = sql();
    await q`DELETE FROM documents WHERE id=${id}`;
    return json({ ok: true });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

import { sql, ready, json } from '@/lib/db';

export const dynamic = 'force-dynamic';

// 提供給員工端：所有已完成的文件與切塊（含兩家向量），由瀏覽器自己做檢索
export async function GET() {
  try {
    await ready();
    const q = sql();
    const documents = await q`SELECT id, name, tier, to_char(version_date,'YYYY-MM-DD') AS version_date,
      pages, chunk_count, emb_openai_model, emb_gemini_model, gemini_dim
      FROM documents WHERE chunk_count > 0 ORDER BY id`;
    const chunks = await q`SELECT c.id, c.doc_id, c.ord, c.page_from, c.page_to, c.label, c.content,
      c.emb_openai, c.emb_gemini
      FROM chunks c JOIN documents d ON d.id = c.doc_id
      WHERE d.chunk_count > 0 ORDER BY c.doc_id, c.ord`;
    return json({ documents, chunks });
  } catch (e) {
    return json({ error: e.message }, 500);
  }
}

import './globals.css';

export const metadata = {
  title: '請假條例機器人',
  description: '請假與加班規定問答（RAG）',
};

export default function RootLayout({ children }) {
  return (
    <html lang="zh-Hant">
      <body>{children}</body>
    </html>
  );
}

import { neon } from '@neondatabase/serverless';

let _sql = null;
let _ready = null;

export function sql() {
  if (!_sql) {
    const url = process.env.DATABASE_URL || process.env.POSTGRES_URL;
    if (!url) throw new Error('資料庫未設定：請在 Vercel 連接 Neon（會自動產生 DATABASE_URL）');
    _sql = neon(url);
  }
  return _sql;
}

// 第一次呼叫時自動建表，不需要手動跑 SQL
export async function ready() {
  if (!_ready) {
    _ready = (async () => {
      const q = sql();
      await q`CREATE TABLE IF NOT EXISTS documents (
        id SERIAL PRIMARY KEY,
        name TEXT NOT NULL,
        tier TEXT NOT NULL DEFAULT 'official',
        version_date DATE,
        pages INT,
        chunk_count INT NOT NULL DEFAULT 0,
        emb_openai_model TEXT,
        emb_gemini_model TEXT,
        gemini_dim INT,
        created_at TIMESTAMPTZ NOT NULL DEFAULT now()
      )`;
      await q`CREATE TABLE IF NOT EXISTS chunks (
        id SERIAL PRIMARY KEY,
        doc_id INT NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
        ord INT NOT NULL,
        page_from INT,
        page_to INT,
        label TEXT,
        content TEXT NOT NULL,
        emb_openai JSONB,
        emb_gemini JSONB
      )`;
      await q`CREATE INDEX IF NOT EXISTS chunks_doc_idx ON chunks(doc_id)`;
      await q`CREATE TABLE IF NOT EXISTS query_logs (
        id BIGSERIAL PRIMARY KEY,
        created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
        session_id TEXT,
        employee TEXT,
        question TEXT,
        primary_provider TEXT,
        provider_used TEXT,
        chat_model TEXT,
        fallback BOOLEAN DEFAULT false,
        fallback_reason TEXT,
        retrieval_mode TEXT,
        sources JSONB,
        answer TEXT,
        latency_ms INT,
        error TEXT,
        user_agent TEXT
      )`;
      await q`CREATE INDEX IF NOT EXISTS query_logs_time_idx ON query_logs(created_at DESC)`;
      // v2：分段耗時（向量／檢索／首字／生成）
      await q`ALTER TABLE query_logs ADD COLUMN IF NOT EXISTS timings JSONB`;
    })().catch((e) => {
      _ready = null;
      throw e;
    });
  }
  return _ready;
}

export function isAdmin(req) {
  const pw = process.env.ADMIN_PASSWORD;
  if (!pw) return false;
  return req.headers.get('x-admin-password') === pw;
}

export function json(data, status = 200) {
  return Response.json(data, { status, headers: { 'Cache-Control': 'no-store' } });
}

export function cut(v, n) {
  if (v == null) return null;
  const s = String(v);
  return s.length > n ? s.slice(0, n) : s;
}

// 瀏覽器直接呼叫 OpenAI / Gemini，Key 不經過我們的伺服器
const OA = 'https://api.openai.com/v1';
const GM = 'https://generativelanguage.googleapis.com/v1beta';

// 建索引與查詢必須用同一個 embedding 模型，所以這裡固定
export const EMB = {
  openai: { model: 'text-embedding-3-small' },
  gemini: { model: 'gemini-embedding-001', dim: 768 },
};

export const NAME = { openai: 'OpenAI', gemini: 'Gemini' };

async function fetchJSON(url, opts = {}, timeoutMs = 45000) {
  const ac = new AbortController();
  const t = setTimeout(() => ac.abort(), timeoutMs);
  try {
    const r = await fetch(url, { ...opts, signal: ac.signal });
    const txt = await r.text();
    let j = null;
    try { j = JSON.parse(txt); } catch {}
    if (!r.ok) {
      const msg = j?.error?.message || txt.slice(0, 200) || r.statusText;
      const e = new Error(`HTTP ${r.status}：${msg}`);
      e.status = r.status;
      throw e;
    }
    return j;
  } catch (e) {
    if (e.name === 'AbortError') throw new Error(`逾時（${timeoutMs / 1000} 秒沒有回應）`);
    if (e instanceof TypeError) throw new Error('網路連線失敗：' + e.message);
    throw e;
  } finally {
    clearTimeout(t);
  }
}

const oaHeaders = (key) => ({ 'Content-Type': 'application/json', Authorization: `Bearer ${key}` });
const gmHeaders = (key) => ({ 'Content-Type': 'application/json', 'x-goog-api-key': key });

// ---------- Embeddings ----------
export async function embedOpenAI(key, texts) {
  const out = [];
  for (let i = 0; i < texts.length; i += 64) {
    const j = await fetchJSON(`${OA}/embeddings`, {
      method: 'POST',
      headers: oaHeaders(key),
      body: JSON.stringify({ model: EMB.openai.model, input: texts.slice(i, i + 64) }),
    });
    j.data.sort((a, b) => a.index - b.index).forEach((d) => out.push(d.embedding));
  }
  return out;
}

export async function embedGemini(key, texts, taskType = 'RETRIEVAL_DOCUMENT') {
  const out = [];
  const m = EMB.gemini.model;
  for (let i = 0; i < texts.length; i += 50) {
    const batch = texts.slice(i, i + 50);
    const j = await fetchJSON(`${GM}/models/${m}:batchEmbedContents`, {
      method: 'POST',
      headers: gmHeaders(key),
      body: JSON.stringify({
        requests: batch.map((t) => ({
          model: `models/${m}`,
          content: { parts: [{ text: t }] },
          taskType,
          outputDimensionality: EMB.gemini.dim,
        })),
      }),
    });
    (j.embeddings || []).forEach((e) => out.push(e.values));
  }
  if (out.length !== texts.length) throw new Error('Gemini 向量數量不符');
  return out;
}

export function embedQuery(provider, key, text) {
  return provider === 'openai'
    ? embedOpenAI(key, [text]).then((v) => v[0])
    : embedGemini(key, [text], 'RETRIEVAL_QUERY').then((v) => v[0]);
}

// ---------- Chat（串流 + 降低思考） ----------
// 開啟串流連線：先檢查 HTTP 狀態，錯誤時讀出訊息
async function openStream(url, opts, firstByteMs = 30000) {
  const ac = new AbortController();
  const t = setTimeout(() => ac.abort(), firstByteMs);
  let r;
  try {
    r = await fetch(url, { ...opts, signal: ac.signal });
  } catch (e) {
    clearTimeout(t);
    if (e.name === 'AbortError') throw new Error(`逾時（${firstByteMs / 1000} 秒沒有回應）`);
    throw new Error('網路連線失敗：' + e.message);
  }
  clearTimeout(t);
  if (!r.ok) {
    const txt = await r.text().catch(() => '');
    let msg = txt.slice(0, 300);
    try { msg = JSON.parse(txt)?.error?.message || msg; } catch {}
    const e = new Error(`HTTP ${r.status}：${msg}`);
    e.status = r.status;
    throw e;
  }
  return r;
}

// 讀 Server-Sent Events，一次吐出一個 data 內容
async function* sseData(resp, idleMs = 45000) {
  const reader = resp.body.getReader();
  const dec = new TextDecoder();
  let buf = '';
  while (true) {
    let timer;
    const idle = new Promise((_, rej) => { timer = setTimeout(() => rej(new Error('串流中斷（太久沒有新內容）')), idleMs); });
    const { value, done } = await Promise.race([reader.read(), idle]).finally(() => clearTimeout(timer));
    if (done) break;
    buf += dec.decode(value, { stream: true });
    let i;
    while ((i = buf.indexOf('\n')) >= 0) {
      const line = buf.slice(0, i).trim();
      buf = buf.slice(i + 1);
      if (line.startsWith('data:')) {
        const d = line.slice(5).trim();
        if (d && d !== '[DONE]') yield d;
      }
    }
  }
}

// 不同模型支援的「思考」參數不一樣：依序嘗試，被拒絕（HTTP 400）就換下一個，成功的組合記起來
const workingVariant = new Map();

async function withVariants(cacheKey, variants, isParamError, run) {
  const cached = workingVariant.get(cacheKey);
  const list = cached !== undefined ? [variants[cached], ...variants.filter((_, i) => i !== cached)] : variants;
  let lastErr;
  for (const v of list) {
    try {
      const out = await run(v);
      workingVariant.set(cacheKey, variants.indexOf(v));
      return out;
    } catch (e) {
      lastErr = e;
      if (!(e.status === 400 && isParamError(e.message))) throw e;
    }
  }
  throw lastErr;
}

function geminiVariants(model, fast) {
  if (!fast) return [null];
  if (/2\.5-pro/.test(model)) return [{ thinkingBudget: 128 }, null];
  if (/2\.5|2\.0|1\.5/.test(model)) return [{ thinkingBudget: 0 }, null];
  // Gemini 3 以後與 -latest 別名
  return [{ thinkingLevel: 'low' }, { thinkingBudget: 0 }, null];
}

export async function chatGemini(key, model, system, messages, { onDelta, onFirstToken, fast = true } = {}) {
  const contents = messages.map((m) => ({ role: m.role === 'assistant' ? 'model' : 'user', parts: [{ text: m.content }] }));
  return withVariants(`g:${model}:${fast}`, geminiVariants(model, fast), (msg) => /think/i.test(msg), async (thinking) => {
    const body = { systemInstruction: { parts: [{ text: system }] }, contents };
    if (thinking) body.generationConfig = { thinkingConfig: thinking };
    const r = await openStream(`${GM}/models/${model}:streamGenerateContent?alt=sse`, {
      method: 'POST', headers: gmHeaders(key), body: JSON.stringify(body),
    });
    let text = '', finish = null, block = null;
    for await (const d of sseData(r)) {
      let j;
      try { j = JSON.parse(d); } catch { continue; }
      const c = j?.candidates?.[0];
      if (c?.finishReason) finish = c.finishReason;
      if (j?.promptFeedback?.blockReason) block = j.promptFeedback.blockReason;
      const piece = (c?.content?.parts || []).filter((p) => !p.thought).map((p) => p.text || '').join('');
      if (piece) {
        if (!text) onFirstToken?.();
        text += piece;
        onDelta?.(text);
      }
    }
    text = text.trim();
    if (!text) throw new Error(`Gemini 回傳空白（${block || finish || 'unknown'}）`);
    return { text, thinking: thinking ? JSON.stringify(thinking) : 'default' };
  });
}

export async function chatOpenAI(key, model, system, messages, { onDelta, onFirstToken, fast = true } = {}) {
  const variants = fast ? [{ reasoning_effort: 'low' }, {}] : [{}];
  return withVariants(`o:${model}:${fast}`, variants, (msg) => /reasoning/i.test(msg), async (extra) => {
    const r = await openStream(`${OA}/chat/completions`, {
      method: 'POST',
      headers: oaHeaders(key),
      body: JSON.stringify({ model, stream: true, messages: [{ role: 'system', content: system }, ...messages], ...extra }),
    });
    let text = '';
    for await (const d of sseData(r)) {
      let j;
      try { j = JSON.parse(d); } catch { continue; }
      const piece = j?.choices?.[0]?.delta?.content || '';
      if (piece) {
        if (!text) onFirstToken?.();
        text += piece;
        onDelta?.(text);
      }
    }
    text = text.trim();
    if (!text) throw new Error('OpenAI 回傳空白');
    return { text, thinking: extra.reasoning_effort ? `reasoning_effort=${extra.reasoning_effort}` : 'default' };
  });
}

export function chat(provider, key, model, system, messages, opts) {
  return provider === 'openai'
    ? chatOpenAI(key, model, system, messages, opts)
    : chatGemini(key, model, system, messages, opts);
}

// ---------- 模型清單（讓使用者自己挑，避免模型改名就壞掉） ----------
export async function listOpenAIModels(key) {
  const j = await fetchJSON(`${OA}/models`, { headers: oaHeaders(key) });
  return (j.data || [])
    .map((m) => m.id)
    .filter((id) => /^(gpt|o\d|chatgpt)/.test(id) && !/(audio|realtime|tts|transcribe|image|search|embedding|codex|live)/.test(id))
    .sort();
}

export async function listGeminiModels(key) {
  const j = await fetchJSON(`${GM}/models?pageSize=1000`, { headers: gmHeaders(key) });
  return (j.models || [])
    .filter((m) => (m.supportedGenerationMethods || []).includes('generateContent') && /gemini/.test(m.name) && !/(image|tts|audio|live|embedding)/.test(m.name))
    .map((m) => m.name.replace('models/', ''))
    .sort();
}

// 模型下架或名稱錯誤時，從清單自動挑一個可用的（偏好快速、便宜的型號）
export async function pickModel(provider, key) {
  const list = provider === 'openai' ? await listOpenAIModels(key) : await listGeminiModels(key);
  const desc = (a, b) => b.localeCompare(a, 'en', { numeric: true });
  const tiers = provider === 'openai'
    ? [/luna/, /^gpt-[\d.]+-mini$/, /mini/, /^gpt-[\d.]+$/]
    : [/^gemini-flash-lite-latest$/, /flash-lite(?!.*(preview|exp))/, /^gemini-flash-latest$/, /flash(?!.*(preview|exp))/, /flash/];
  for (const re of tiers) {
    const hit = list.filter((m) => re.test(m) && !/\d{4}-\d{2}-\d{2}|\d{3,}$/.test(m)).sort(desc)[0];
    if (hit) return hit;
  }
  return list.sort(desc)[0] || null;
}

export function isModelGone(e) {
  return e?.status === 404 || /deprecat|not found|does not exist|not supported for generateContent/i.test(e?.message || '');
}

// 在瀏覽器解析 PDF（pdf.js 從 CDN 載入），PDF 檔本身不上傳
const VER = '4.10.38';
const ROOT = `https://cdn.jsdelivr.net/npm/pdfjs-dist@${VER}/`;

function loadPdfjs() {
  if (window.pdfjsLib) return Promise.resolve(window.pdfjsLib);
  if (window.__pdfjsLoading) return window.__pdfjsLoading;
  window.__pdfjsLoading = new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error('pdf.js 載入逾時，請檢查網路')), 20000);
    window.__pdfjsReady = (lib) => {
      clearTimeout(timer);
      lib.GlobalWorkerOptions.workerSrc = ROOT + 'build/pdf.worker.min.mjs';
      window.pdfjsLib = lib;
      resolve(lib);
    };
    const s = document.createElement('script');
    s.type = 'module';
    s.textContent = `import * as lib from '${ROOT}build/pdf.min.mjs'; window.__pdfjsReady(lib);`;
    document.head.appendChild(s);
  });
  return window.__pdfjsLoading;
}

// 回傳每頁文字陣列
export async function extractPdfPages(file) {
  const lib = await loadPdfjs();
  const data = new Uint8Array(await file.arrayBuffer());
  const doc = await lib.getDocument({
    data,
    cMapUrl: ROOT + 'cmaps/',
    cMapPacked: true,
    standardFontDataUrl: ROOT + 'standard_fonts/',
  }).promise;
  const pages = [];
  for (let p = 1; p <= doc.numPages; p++) {
    const page = await doc.getPage(p);
    const tc = await page.getTextContent();
    let s = '';
    for (const it of tc.items) {
      if (!('str' in it)) continue;
      s += it.str;
      if (it.hasEOL) s += '\n';
    }
    pages.push(s);
  }
  return pages;
}

// API Key 與偏好只存在「這台電腦的這個瀏覽器」(localStorage)，不會送到伺服器
const KEY = 'leavebot.settings.v1';

export const DEFAULTS = {
  openaiKey: '',
  geminiKey: '',
  primary: 'gemini', // gemini 免費版當主力，失敗自動改用 OpenAI
  openaiModel: 'gpt-5.6-luna',
  geminiModel: 'gemini-flash-lite-latest',
  employee: '',
  v: 2,
  fast: true, // 快速模式：降低模型「思考」，回答快很多
};

export function loadSettings() {
  if (typeof window === 'undefined') return { ...DEFAULTS };
  try {
    const saved = JSON.parse(localStorage.getItem(KEY) || '{}');
    // v2：舊版預設模型（已下架或較慢）換成新預設，Key 保留
    if ((saved.v || 1) < 2) {
      if (saved.openaiModel === 'gpt-5-mini') delete saved.openaiModel;
      if (saved.geminiModel === 'gemini-flash-latest') delete saved.geminiModel;
      saved.v = 2;
      localStorage.setItem(KEY, JSON.stringify({ ...DEFAULTS, ...saved }));
    }
    return { ...DEFAULTS, ...saved };
  } catch {
    return { ...DEFAULTS };
  }
}

export function saveSettings(s) {
  try {
    localStorage.setItem(KEY, JSON.stringify(s));
  } catch {}
}

export function clearKeys() {
  const s = loadSettings();
  s.openaiKey = '';
  s.geminiKey = '';
  saveSettings(s);
  return s;
}

export function sessionId() {
  try {
    let id = sessionStorage.getItem('leavebot.sid');
    if (!id) {
      id = Math.random().toString(36).slice(2, 10) + Date.now().toString(36);
      sessionStorage.setItem('leavebot.sid', id);
    }
    return id;
  } catch {
    return 'na';
  }
}

export const TIER = {
  official: { label: '正式辦法', rank: 1 },
  notice: { label: '補充公告', rank: 2 },
  faq: { label: '輔助說明／FAQ', rank: 3 },
};

// 依「第 N 條」「QN」切塊；找不到條號時改用固定長度切塊
const NUM = '[0-9０-９一二三四五六七八九十百零]+';
const MARK_SRC = `(?:第\\s*${NUM}\\s*條|Q\\s*\\d+(?=[\\s　]|[^\\x00-\\x7F]))`;
const MARK_AT_LINE = new RegExp(`^[ \\t　]*${MARK_SRC}`, 'gm');
// 條號／題號／項次開頭的行不要跟上一行合併
const KEEP_BREAK = new RegExp(`\\n(?=[ \\t　]*(?:${MARK_SRC}|[0-9]+[.、]|[（(][0-9一二三四五六七八九十]+[）)]|[一二三四五六七八九十]+、))`);

// PDF 擷取出的中文常在句子中間斷行，把它接回去
// 很多中文 PDF 字型會吐出「康熙部首」相似字（⽇⽉⼈⼯），外觀一樣但編碼不同，會害搜尋找不到
// 部首補充區（U+2E80–2EFF）沒有標準對應，手動補常見的
const SUPP = { '⻑': '長', '⻝': '食', '⻄': '西', '⻘': '青', '⻆': '角', '⻤': '鬼', '⻩': '黃', '⻣': '骨', '⻲': '龜', '⻢': '馬', '⻨': '麥', '⻬': '齊', '⻭': '齒', '⻯': '龍', '⻓': '長', '⻔': '門', '⻜': '飛', '⻅': '見', '⻋': '車', '⻛': '風', '⻡': '首', '⻞': '頁', '⻦': '鳥', '⻰': '龍', '⺠': '民', '⺟': '母', '⺩': '王', '⻊': '足', '⻍': '辶' };
export function normalizeCJK(s) {
  return String(s).replace(/[\u2E80-\u2FDF]/g, (c) => SUPP[c] || c.normalize('NFKC'));
}

function cleanPage(raw) {
  const t = normalizeCJK(raw)
    .replace(/([\u3400-\u9fff])[ \t　]+(?=[\u3400-\u9fff])/g, '$1')
    .replace(/\r/g, '').replace(/[ \t]+\n/g, '\n').replace(/\n{2,}/g, '\n');
  const lines = t.split('\n');
  let out = '';
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i];
    if (i === 0) { out = line; continue; }
    const prevEnd = out.slice(-1);
    const boundary = /[。！？：:；]$/.test(out) || !out.trim();
    const keep = KEEP_BREAK.test('\n' + line);
    if (boundary || keep) out += '\n' + line;
    else out += (/[A-Za-z0-9]$/.test(prevEnd) && /^[A-Za-z0-9]/.test(line) ? ' ' : '') + line;
  }
  return out.trim();
}

function pageAt(starts, offset) {
  let p = 0;
  for (let i = 0; i < starts.length; i++) if (starts[i] <= offset) p = i;
  return p + 1;
}

function slide(text, size, overlap) {
  const parts = [];
  for (let i = 0; i < text.length; i += size - overlap) {
    parts.push({ start: i, text: text.slice(i, i + size) });
    if (i + size >= text.length) break;
  }
  return parts;
}

export function chunkPages(rawPages) {
  const pages = rawPages.map(cleanPage);
  const starts = [];
  let full = '';
  pages.forEach((p) => {
    starts.push(full.length);
    full += p + '\n';
  });

  const idx = [];
  let m;
  MARK_AT_LINE.lastIndex = 0;
  while ((m = MARK_AT_LINE.exec(full))) idx.push(m.index);

  let segs = [];
  if (idx.length >= 2) {
    if (idx[0] > 0) segs.push({ start: 0, end: idx[0] });
    idx.forEach((s, i) => segs.push({ start: s, end: i + 1 < idx.length ? idx[i + 1] : full.length }));
  } else {
    segs = slide(full, 600, 100).map((p) => ({ start: p.start, end: p.start + p.text.length }));
  }

  const chunks = [];
  for (const s of segs) {
    const text = full.slice(s.start, s.end).trim();
    if (text.length < 6) continue;
    const firstLine = text.split('\n')[0].trim();
    const label = firstLine.length > 40 ? firstLine.slice(0, 40) + '…' : firstLine;
    const pieces = text.length > 900 ? slide(text, 700, 120) : [{ start: 0, text }];
    pieces.forEach((pc, k) => {
      chunks.push({
        ord: chunks.length,
        label: k === 0 ? label : `${label}（續 ${k}）`,
        content: pc.text.trim(),
        page_from: pageAt(starts, s.start + pc.start),
        page_to: pageAt(starts, s.start + pc.start + pc.text.length - 1),
      });
    });
  }
  return { chunks, pages: rawPages.length };
}

// 從檔名猜文件等級與版本日期，管理者可再修改
export function guessMeta(filename) {
  const name = filename.replace(/\.pdf$/i, '');
  const tier = /faq|問答|q&a|說明/i.test(name) ? 'faq' : /公告|補充/.test(name) ? 'notice' : 'official';
  const y = name.match(/(20\d{2})/);
  return { name, tier, version_date: y ? `${y[1]}-01-01` : '' };
}

import { TIER } from './settings';
import { normalizeCJK } from './chunk';

export function cosine(a, b) {
  if (!a || !b || a.length !== b.length) return null;
  let d = 0, na = 0, nb = 0;
  for (let i = 0; i < a.length; i++) {
    d += a[i] * b[i];
    na += a[i] * a[i];
    nb += b[i] * b[i];
  }
  return na && nb ? d / Math.sqrt(na * nb) : null;
}

const STOP = new Set(['怎麼', '麼辦', '什麼', '請問', '如何', '一下', '的話', '是不', '不是', '可以', '要多', '多早', '我要', '我的', '有沒', '沒有', '嗎？', '一定']);

export function grams(s) {
  const t = normalizeCJK(s).toLowerCase().replace(/[^\p{L}\p{N}]+/gu, ' ');
  const set = new Set();
  for (const w of t.split(' ')) {
    if (!w) continue;
    if (/^[a-z0-9]+$/.test(w)) {
      if (w.length > 1 || /\d/.test(w)) set.add(w);
      continue;
    }
    if (w.length === 1) set.add(w);
    for (let i = 0; i < w.length - 1; i++) {
      const g = w.slice(i, i + 2);
      if (!STOP.has(g)) set.add(g);
    }
  }
  return set;
}

export function prepareKB(kb) {
  const docs = new Map(kb.documents.map((d) => [d.id, d]));
  const chunks = kb.chunks.map((c) => ({ ...c, doc: docs.get(c.doc_id), g: grams(c.label + ' ' + c.content) }));
  const has = {
    openai: chunks.some((c) => c.emb_openai),
    gemini: chunks.some((c) => c.emb_gemini),
  };
  return { documents: kb.documents, chunks, has };
}

// 混合檢索：向量（有就用）70% + 關鍵字 30%；向量都失敗時只用關鍵字
export function search(kb, query, qvec, provider, k = 6) {
  const qg = grams(query);
  const field = provider === 'openai' ? 'emb_openai' : 'emb_gemini';
  const scored = kb.chunks.map((c) => {
    let hit = 0;
    qg.forEach((g) => { if (c.g.has(g)) hit++; });
    const kw = qg.size ? hit / qg.size : 0;
    const v = qvec ? cosine(qvec, c[field]) : null;
    const score = v != null ? 0.7 * v + 0.3 * kw : kw;
    return { c, kw, v, score };
  });
  scored.sort((a, b) => b.score - a.score);
  const picked = scored.slice(0, k);
  // 每份文件最相關的那段也帶進來，才看得出不同文件之間的差異
  const top = picked[0]?.score || 0;
  const seen = new Set(picked.map((p) => p.c.doc_id));
  for (const s of scored) {
    if (picked.length >= k + 3) break;
    if (!seen.has(s.c.doc_id) && s.score >= top * 0.6 && s.score > 0) {
      picked.push(s);
      seen.add(s.c.doc_id);
    }
  }
  return picked.filter((p) => p.score > 0);
}

export function pageText(c) {
  return c.page_from === c.page_to || !c.page_to ? `第${c.page_from}頁` : `第${c.page_from}-${c.page_to}頁`;
}

export function buildContext(hits) {
  return hits
    .map((h, i) => {
      const d = h.c.doc;
      const t = TIER[d.tier] || TIER.official;
      return `[資料${i + 1}] 文件：${d.name}｜等級：${t.label}（權威順位 ${t.rank}）｜版本日期：${d.version_date || '未標示'}｜${pageText(h.c)}｜段落：${h.c.label}\n${h.c.content}`;
    })
    .join('\n\n');
}

export function systemPrompt(docList) {
  const today = new Date().toISOString().slice(0, 10);
  const docs = docList
    .map((d) => `- ${d.name}（${(TIER[d.tier] || TIER.official).label}，版本日期 ${d.version_date || '未標示'}）`)
    .join('\n');
  return `你是公司的「請假條例機器人」，回答同仁關於請假、加班、補休、特休等規定的問題。今天是 ${today}。

目前知識庫的文件：
${docs}

回答規則：
1. 只能根據使用者訊息中的「參考資料」回答，不可以自己補充法條或數字。參考資料沒有寫到的，就回答「目前的文件沒有寫到這一點，建議洽詢人力資源部」。
2. 文件權威順序：權威順位數字越小越優先（正式辦法 > 補充公告 > 輔助說明／FAQ）；同一順位時，版本日期較新的優先。若正式辦法本身寫明與 FAQ 不一致時以辦法為準，也要遵守。
3. 先用一兩句話給出結論（以最優先的文件為準），再補充必要細節。每個重點後面標出處，格式：【文件名稱 第X頁 第N條或QN】。
4. 如果不同文件對同一件事的說法不一致，一定要在最後加一段「⚠️ 版本差異提醒」：逐點列出每份文件怎麼寫（含版本日期），並說明以哪一份為準、原因是什麼，提醒同仁舊的說法已不適用。說法一致或只有一份文件提到時，不要加這一段。
5. 使用繁體中文，語氣親切、簡潔，使用條列讓同仁容易看懂。`;
}
