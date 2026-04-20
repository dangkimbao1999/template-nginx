# Nginx Reverse Proxy với Docker Compose

Project này tạo một Nginx gateway trung tâm để nhận request từ domain/subdomain và chuyển tiếp về đúng project phía sau.

Hiện đã cấu hình sẵn:

- `iambao.me` -> `host.docker.internal:3000`
- `blog.iambao.me` -> `host.docker.internal:3001`

## Cấu trúc

```text
.
|-- docker-compose.yml
|-- nginx/
|   |-- nginx.conf
|   `-- conf.d/
|       |-- default.conf
|       |-- blog.iambao.me.conf
|       `-- iambao.me.conf
|-- certbot/
|   |-- conf/
|   `-- www/
`-- logs/
```

## Cách hoạt động

- Container `nginx-proxy` mở cổng `80` và `443`.
- Mỗi file trong `nginx/conf.d` tương ứng với một domain hoặc subdomain.
- Nginx proxy request từ container về app đang chạy trên máy host qua `host.docker.internal`.
- Không cần đưa app vào cùng Docker network nếu app đang chạy trực tiếp trên máy.

## Khởi động

```bash
docker compose up -d
```

Kiểm tra cấu hình:

```bash
docker compose exec nginx-proxy nginx -t
```

## Cấu hình hiện tại

- [nginx/conf.d/iambao.me.conf](C:/Users/dangk/Documents/nginx/nginx/conf.d/iambao.me.conf:1): trỏ `iambao.me` về `localhost:3000`
- [nginx/conf.d/blog.iambao.me.conf](C:/Users/dangk/Documents/nginx/nginx/conf.d/blog.iambao.me.conf:1): trỏ `blog.iambao.me` về `localhost:3001`

Do Nginx chạy trong container, nội bộ cấu hình sẽ dùng `host.docker.internal` thay vì `localhost`.

## Thêm domain mới

Ví dụ muốn trỏ `shop.iambao.me` về app trên máy host cổng `4000`, tạo file `nginx/conf.d/shop.iambao.me.conf`:

```nginx
upstream shop_upstream {
    server host.docker.internal:4000;
    keepalive 32;
}

server {
    listen 80;
    server_name shop.iambao.me;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://shop_upstream;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Sau đó reload:

```bash
docker compose restart nginx-proxy
```

## Trỏ DNS

- Tạo bản ghi `A` hoặc `CNAME` cho domain/subdomain về IP server chạy Nginx.
- Ví dụ:
  - `iambao.me -> <server-ip>`
  - `blog.iambao.me -> <server-ip>`

## SSL với Let's Encrypt

Project đã mount sẵn thư mục:

- `certbot/www` để xác thực domain
- `certbot/conf` để chứa certificate

Nếu bạn muốn, mình có thể làm tiếp bước tự động SSL bằng `certbot` trong chính `docker-compose.yml`.
