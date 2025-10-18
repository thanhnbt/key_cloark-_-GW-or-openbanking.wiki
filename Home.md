<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

### 1. Ý nghĩa của việc "không cần introspect token qua Authorization Server"

Bình thường, khi một API nhận được access token từ client, nó phải **gửi lại token về Authorization Server (AS)** để hỏi: *token này còn hợp lệ không, đã bị thu hồi hay chưa, có đúng scope không…* — việc đó gọi là **introspection** (chuẩn RFC 7662).

Tuy nhiên, trong RFC 9068, access token có dạng **JWT tự chứa dữ liệu xác thực**, bao gồm tất cả thông tin cần thiết như `iss`, `sub`, `aud`, `exp`, `scope`, v.v. và **được ký bằng private key của Authorization Server**.

Vì vậy, **Resource Server chỉ cần kiểm tra token đó tại chỗ (offline)** mà không phải gọi lại AS mỗi lần:

1. Dùng public key (từ JWKS endpoint của AS) để kiểm tra chữ ký của token.
2. Kiểm tra các claim chuẩn (`iss`, `aud`, `exp`, `iat`, …).
3. Nếu tất cả đều hợp lệ, coi token là hợp lệ.

→ Không có HTTP round-trip đến Authorization Server → Hiệu suất cao hơn, độ trễ thấp hơn, đặc biệt quan trọng cho hệ thống API banking có throughput cao.

### 2. Vì sao nói là "gần như hoàn chỉnh" chứ không hoàn toàn

JWT profile theo RFC 9068 **giúp giảm tối đa phụ thuộc vào introspection** nhưng **không loại bỏ introspection hoàn toàn** trong mọi tình huống. Có vài lý do:

#### Lý do 1: Không thể kiểm tra token bị thu hồi

Nếu một access token bị revoke sau khi phát hành, resource server **không thể biết điều đó** chỉ bằng cách kiểm tra chữ ký.
→ Cần có một cơ chế bổ sung (ví dụ: status list / global revocation list) hoặc fallback introspection cho các hành động nhạy cảm.[^1]

#### Lý do 2: Vấn đề key rotation (thay đổi khóa)

Khi AS thay key ký token (rotate JWKS), resource server có thể bị lỗi xác thực nếu chưa cập nhật JWKS cache.
→ Một số hệ thống dùng introspection tạm thời khi JWKS chưa đồng bộ.

#### Lý do 3: Tình huống cấu hình đặc biệt

- Một số resource servers không có thư viện cryptography đủ mạnh để kiểm chữ ký JWT.[^2]
- Có thể yêu cầu introspection cho audit hoặc logging để AS chịu trách nhiệm về token.


#### Lý do 4: Không phù hợp với token dạng "opaque"

RFC 9068 chỉ áp dụng cho **self-contained JWT tokens**, không cho các "reference tokens" (opaque tokens). Những hệ thống cũ hoặc yêu cầu bảo mật đặc biệt vẫn dùng introspection.

### 3. Tóm lại

- **Hoàn chỉnh trong hoạt động thường ngày**: Resource servers validate JWT offline không cần introspection → tốc độ nhanh, giảm tải cho Authorization Server.
- **Không hoàn chỉnh tuyệt đối**: Khi cần biết token có bị revoke, cần introspection hoặc cơ chế khác (như global revocation list) để đảm bảo tính an toàn.


### 4. Mô hình áp dụng thực tế

Một kiến trúc "gần như hoàn chỉnh" thường sử dụng **hybrid mode**:

- **JWKS validation (offline)** cho phần lớn request.
- **Introspection (online)** cho các giao dịch nhạy cảm hoặc khi token hết hạn / JWKS lỗi.[^3]

Điều này cho phép hệ thống vận hành hiệu suất cao, vẫn duy trì được độ an toàn cần thiết khi xử lý dữ liệu tài chính hoặc ngân hàng.
<span style="display:none">[^10][^11][^12][^13][^14][^15][^16][^17][^18][^19][^20][^4][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://www.ietf.org/archive/id/draft-parecki-oauth-global-token-revocation-05.html

[^2]: https://stackoverflow.com/questions/46802954/is-introspection-endpoint-needed-for-jwt-token

[^3]: https://dev.to/mechcloud_academy/choosing-between-jwks-and-token-introspection-for-oauth-20-token-validation-1h9d

[^4]: https://datatracker.ietf.org/doc/html/rfc9068

[^5]: https://www.scalekit.com/blog/json-web-token-rfc9068

[^6]: https://auth0.com/blog/how-the-jwt-profile-for-oauth-20-access-tokens-became-rfc9068/

[^7]: https://oauth.net/2/

[^8]: https://www.scalekit.com/blog/oauth-2-0-token-introspection-rfc-7662

[^9]: https://github.com/ory/fosite/issues/410

[^10]: https://www.oauth.com/oauth2-servers/token-introspection-endpoint/

[^11]: https://nttdata-dach.github.io/posts/as-konggateway-tokenvalidation/

[^12]: https://stackoverflow.blog/2022/12/22/the-complete-guide-to-protecting-your-apis-with-oauth2/

[^13]: https://sciauth.org/2021/10/22/rfc9068.html

[^14]: https://bok.idpro.org/article/id/99/

[^15]: https://www.janbrennenstuhl.eu/jwt-vs-oauth/

[^16]: https://fusionauth.io/articles/tokens/jwt-components-explained

[^17]: https://oauth.net/2/jwt-access-tokens/

[^18]: https://frontegg.com/blog/oauth-vs-jwt

[^19]: https://docs.streamnative.io/cloud/security/authentication/service-accounts/use-oauth/oauth-overview

[^20]: https://www.rfc-editor.org/errata_search.php?errata_type=2\&presentation=table\&rec_status=15

