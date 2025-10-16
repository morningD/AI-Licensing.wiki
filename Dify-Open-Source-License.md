### Readings:
[Dify Open Source License](https://github.com/langgenius/dify/blob/main/LICENSE)

[Dify Open Source License (Initial Version)](https://github.com/langgenius/dify/blob/db896255d625e2418787f1b53f0dac091c57df1e/LICENSE)

[Dify.AI: 46,558 Lines of Code, Fully Open Source](https://dify.ai/blog/dify-open-source)

### License Text
```
# Open Source License

Dify is licensed under a modified version of the Apache License 2.0, with the following additional conditions:

1. Dify may be utilized commercially, including as a backend service for other applications or as an application development platform for enterprises. Should the conditions below be met, a commercial license must be obtained from the producer:

a. Multi-tenant service: Unless explicitly authorized by Dify in writing, you may not use the Dify source code to operate a multi-tenant environment.
    - Tenant Definition: Within the context of Dify, one tenant corresponds to one workspace. The workspace provides a separated area for each tenant's data and configurations.

b. LOGO and copyright information: In the process of using Dify's frontend, you may not remove or modify the LOGO or copyright information in the Dify console or applications. This restriction is inapplicable to uses of Dify that do not involve its frontend.
    - Frontend Definition: For the purposes of this license, the "frontend" of Dify includes all components located in the `web/` directory when running Dify from the raw source code, or the "web" image when running Dify with Docker.

2. As a contributor, you should agree that:

a. The producer can adjust the open-source agreement to be more strict or relaxed as deemed necessary.
b. Your contributed code may be used for commercial purposes, including but not limited to its cloud business operations.

Apart from the specific conditions mentioned above, all other rights and restrictions follow the Apache License 2.0. Detailed information about the Apache License 2.0 can be found at http://www.apache.org/licenses/LICENSE-2.0.

The interactive design of this product is protected by appearance patent.

© 2025 LangGenius, Inc.
```

### Features:
- Based on the Apache-2.0 License but includes additional conditions.
- Prohibits using Dify to operate as a SaaS or multi-tenant service.
- Contains an advertising-style clause requiring the display of Dify’s logo in the frontend when applicable.

### Comments:
1. Direct violation of the Apache Software Foundation (ASF) license reuse policy:
[May I re-use (and modify) the Apache License 2.0 itself?](https://www.apache.org/foundation/license-faq.html#mod-license)

`This means that the terms 'Apache License', 'Apache', and any similar references to the ASF cannot appear in your modified license, other than to state that it differs from the original.`

`Also, you cannot use 'Apache' in the name of the modified license. Names like "Apache License with such-and-such clause", for example, are not acceptable, as they cause confusion.`

2. Conflicts with the [OSD](https://opensource.org/osd): 
- The logo removal prohibition conflicts with OSD #3 (Derived Works), which guarantees the right to modify.
- The multi-tenant service restriction conflicts with OSD #6 (No Discrimination Against Fields of Endeavor), which forbids limiting use in specific business contexts.
