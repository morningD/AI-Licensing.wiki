### Readings

[Redis Legal Hub](https://redis.io/legal/licenses/)

[Server Side Public License (SSPL)](https://www.mongodb.com/legal/licensing/server-side-public-license)

[Redis Source Available License 2.0 (RSALv2) Agreement](https://redis.io/legal/rsalv2-agreement/)

[GNU Affero General Public License (AGPL)](https://www.gnu.org/licenses/agpl-3.0.en.html)

[Redis Adopts Dual Source-Available Licensing](https://redis.io/blog/redis-adopts-dual-source-available-licensing/)

[Redis 修改开源协议！云厂商真的在白嫖开源社区吗？](https://open-digger.cn/blog/2024-04-04-redis-analysis)

---

### Background (Gen By ChatGPT)

Version | 7.2 and earlier | 7.4 | 8+
-- | -- | -- | --
Referred to as | Redis | Redis Community Edition | Redis Open Source
License | BSD-3-Clause | RSALv2 or SSPLv1 | RSALv2 or SSPLv1 or AGPLv3

License | Open Source Approval? | Copyleft Strength | Service (SaaS/hosting) implications | Commercial service risk
-- | -- | -- | -- | --
RSALv2 | No | Low (non-copyleft) | Prohibits providing software’s functionality as a managed service to third-parties. | High risk if you host service for others.
SSPLv1 | No | High (strong copyleft for services) | If you offer the software (or derivative) as a service, must release full service source. | Very high risk if hosting; likely need commercial license.
AGPLv3 | Yes | High (copyleft + network clause) | If you modify and distribute, or let users interact over network, must release source. | Moderate to high risk for service use; internal use less risky.


### 🧩 Key Differences: SSPL v1 vs GPL v3

Aspect | GPL v3 | SSPL v1
-- | -- | --
Created by | Free Software Foundation | MongoDB, Inc. (2018)
Base text | N/A | **GPL v3 with modified Section 13**
Intent | Protect user freedoms on code distribution | Prevent unreciprocated cloud commercialization
Main change | N/A | Adds “as a service” clause requiring full service-stack source release
Result | OSI-approved open source license | Source-available, not open source


`
13. Offering the Program as a Service.
If you make the functionality of the Program or a modified version available to third parties as a service, you must make the Service Source Code available via network download to everyone at no charge, under the terms of this License. Making the functionality of the Program or modified version available to third parties as a service includes, without limitation, enabling third parties to interact with the functionality of the Program or modified version remotely through a computer network, offering a service the value of which entirely or primarily derives from the value of the Program or modified version, or offering a service that accomplishes for users the primary purpose of the Program or modified version.`

`“Service Source Code” means the Corresponding Source for the Program or the modified version, and the Corresponding Source for all programs that you use to make the Program or modified version available as a service, including, without limitation, management software, user interfaces, application program interfaces, automation software, monitoring software, backup software, storage software and hosting software, all such that a user could run an instance of the service using the Service Source Code you make available.
`

### 🕰 Key Milestones

1. **BSD 3-Clause license (pre-7.x)**

   * Redis for many years was distributed under the permissive three-clause BSD license. ([[Redis](https://redis.io/legal/licenses/?utm_source=chatgpt.com)][1])
   * This meant users could use, modify, distribute Redis commercially or non-commercially, without (much) constraint.

2. **Partial module licensing changes (2018-2019)**

   * While the core remained under BSD, some modules (e.g., RediSearch, RedisGraph, etc) had their licenses changed from AGPL to Apache 2 with “Commons Clause”, then later to a source-available model. ([[Wikipedia](https://en.wikipedia.org/wiki/Redis_%28company%29?utm_source=chatgpt.com)][2])
   * Example: In August 2018 Redis Labs clarified the core was still BSD, but the modules changed. ([[Redis](https://redis.io/blog/redis-license-bsd-will-remain-bsd?utm_source=chatgpt.com)][3])

3. **March 2024: Switch from BSD to dual-source-available license**

   * On March 20, 2024, Redis announced that from version 7.4 onward, the core would no longer be released under BSD, but under a **dual-license**: either the Redis Source Available License v2 (RSALv2) or the Server Side Public License v1 (SSPLv1). ([[Redis](https://redis.io/blog/redis-adopts-dual-source-available-licensing/?utm_source=chatgpt.com)][4])
   * Their rationale: cloud providers were taking the freely licensed Redis code and offering it as a managed service (in effect commoditizing Redis’s investment) and the company wanted a licensing model that protects that scenario. ([[TechCrunch](https://techcrunch.com/2024/08/23/after-changing-its-license-redis-drops-its-biggest-release-yet/?utm_source=chatgpt.com)][5])
   * They emphasized that the change **was not retroactive**: versions up to 7.2 (and earlier) remain under BSD. ([[Redis](https://redis.io/blog/redis-adopts-dual-source-available-licensing/?utm_source=chatgpt.com)][4])

4. **May (or circa) 2025: Introduction of a tri-license model**

   * With the release of Redis 8, Redis moved to a tri-license: RSALv2 **or** SSPLv1 **or** the GNU Affero General Public License v3 (AGPLv3). ([[Redis](https://redis.io/legal/licenses/?utm_source=chatgpt.com)][1])
   * The AGPLv3 is an OSI-approved open source license (copyleft, network-service oriented). The move intended to give “true open source” option alongside the source-available ones. ([[Redis](https://redis.io/legal/licenses/?utm_source=chatgpt.com)][1])

---

### 🎯 Why did they make these changes?

* Under the permissive BSD license, large cloud providers could take Redis, host it, monetize it, and yet contribute little back. This undermined the ability of Redis Ltd. (the company behind Redis) to fund development, monetize advanced features, protect brand, etc. ([[TechCrunch](https://techcrunch.com/2024/08/23/after-changing-its-license-redis-drops-its-biggest-release-yet/?utm_source=chatgpt.com)][5])
* By moving to a source-available license (RSALv2/SSPLv1), they restricted usage when Redis is used as a managed service (SSPL) or provided “free for internal use but not as a service” (RSAL). ([[Redis](https://redis.io/blog/redis-adopts-dual-source-available-licensing/?utm_source=chatgpt.com)][4])
* The tri-license shift later seems motivated by community pushback (since RSAL and SSPL are *not* OSI-approved open source licenses) and a desire to provide a fully open source alternative (AGPLv3) while retaining the business model. ([[Redis](https://redis.io/legal/licenses/?utm_source=chatgpt.com)][1])

---

### 📝 Implications for Users

* If you are using Redis **version 7.2 or earlier**, you are still under the BSD 3-clause terms. The license change does *not* retroactively affect those older versions. ([[Redis](https://redis.io/blog/redis-adopts-dual-source-available-licensing/?utm_source=chatgpt.com)][4])
* If you upgrade to version 7.4 or later (but before 8.x) you would be under the dual-source-available regime (RSALv2 or SSPLv1). That means more restrictions, especially around providing the software as a service.
* With version 8.x, you have the tri-license choice. If you choose AGPLv3, you must comply with strong copyleft obligations (especially if you modify and provide the software over a network). If you choose RSALv2/SSPLv1 you face their restrictions.
* For cloud service providers or those turning Redis into a hosted offering, the licensing shift meant they must either negotiate commercial terms with Redis Ltd. or abide by the more restrictive source-available licenses. ([[Redis](https://redis.io/blog/what-redis-license-change-means-for-our-managed-service-providers/?utm_source=chatgpt.com)][6])
* For typical self-hosted uses (e.g., you run Redis internally to support your application, you don’t offer Redis as a service to external customers), many users found the impact minimal. But differentiation becomes important if you are in the “managed service” business.

---

### ✅ Summary

* Core Redis started under BSD.
* Then modules/licensing shifts in 2018-2019.
* March 2024: big shift – core moves from BSD to dual (RSALv2 + SSPLv1) starting with v7.4.
* May/2025: tri-license introduced (RSALv2 + SSPLv1 + AGPLv3) from v8 onward.
* The motive: protect the project’s sustainability and revenue model, particularly vs major cloud providers; respond to community concerns; offer open source option again.
* Users need to check **which version** of Redis they are using, and **what license** applies to that version — especially if they provide or plan to provide Redis as a service.


[1]: https://redis.io/legal/licenses/?utm_source=chatgpt.com "Licenses | Redis"
[2]: https://en.wikipedia.org/wiki/Redis_%28company%29?utm_source=chatgpt.com "Redis (company)"
[3]: https://redis.io/blog/redis-license-bsd-will-remain-bsd?utm_source=chatgpt.com "Redis’ License is BSD and will remain BSD | Redis"
[4]: https://redis.io/blog/redis-adopts-dual-source-available-licensing/?utm_source=chatgpt.com "Redis Adopts Dual Source-Available Licensing | Redis"
[5]: https://techcrunch.com/2024/08/23/after-changing-its-license-redis-drops-its-biggest-release-yet/?utm_source=chatgpt.com "After changing its license, Redis drops its biggest release yet | TechCrunch"
[6]: https://redis.io/blog/what-redis-license-change-means-for-our-managed-service-providers/?utm_source=chatgpt.com "What Redis License Change Means for Our Managed Service Providers | Redis"
