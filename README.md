\# Odoo Lab - Bài làm cá nhân



\## 1. Repo này dùng để làm gì

Repo chứa phần cấu hình và code để dựng hệ thống Odoo 19 bằng Docker.

Ai tải repo về cũng có thể dựng lại hệ thống giống hệt nhau.



\## 2. Những thứ ĐƯA vào git

| Thứ | Vì sao |

|---|---|

| `compose.yaml` | Bảo Docker dựng Odoo và database. Có file này là chạy lại được hệ thống. |

| `.env.example` | File cấu hình mẫu, mật khẩu chỉ là chữ giả. |

| `config/odoo.conf.example` | File cấu hình Odoo mẫu, cũng chỉ có mật khẩu giả. |

| `addons/` | Chứa các module mình tự viết (Lab Equipment, Sales Extension). Đây là code quan trọng nhất. |

| `docs/` | Tài liệu, kịch bản test. |

| `.gitignore` | Danh sách những thứ không cho lên git. |



\## 3. Những thứ KHÔNG đưa vào git

| Thứ | Vì sao |

|---|---|

| `.env` và `config/odoo.conf` (bản thật) | Chứa mật khẩu thật, lên git là bị lộ. |

| Database và filestore | Đây là dữ liệu chạy của Odoo, nằm trong Docker volume. Có thể chứa dữ liệu thật và rất nặng. |

| `backups/`, `\*.sql`, `\*.dump` | File sao lưu, có thể chứa dữ liệu thật. |

| `\_\_pycache\_\_/`, `\*.pyc` | File rác Python tự sinh ra. |



\## 4. Nguyên tắc chung

Git chỉ chứa thứ do mình viết hoặc cấu hình (code, file mẫu).

Dữ liệu và mật khẩu thì không đưa vào.

Bản mẫu (.example) lên git để người khác biết cần điền gì.

Bản thật nằm trên máy mỗi người và bị .gitignore chặn.



\## 5. Cách chạy lại hệ thống

1\. Tải repo về.

2\. Copy `.env.example` thành `.env`, đổi mật khẩu.

3\. Copy `config/odoo.conf.example` thành `config/odoo.conf`, đổi mật khẩu master.

4\. Chạy lệnh `docker compose up -d`.

5\. Mở trình duyệt vào `http://localhost:8069`.



\## 6. Tài liệu tham khảo

Odoo 19 ERP Docker Custom Module Guide (tài liệu thầy cung cấp).

