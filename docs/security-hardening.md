# Security hardening

ERPNext is designed to be reachable, which is convenient during setup and dangerous in production. These are the changes that matter, in the order I would make them.

## 1. Know what is open to guests

The one that bites. Every whitelisted method marked `allow_guest=True` is callable by anyone on the internet, with no login:

```bash
cd ~/frappe-bench-v15/apps/my_app/my_app && grep -n "allow_guest=True" -A2 api.py
```

Read what each one returns. In a real installation I found an order-lookup endpoint that returned the customer name, the items, the amount and the delivery address to anyone who guessed an order number — and a payroll summary that was guest-accessible too.

A guest endpoint is not a bug by itself; an integration may need it. The bug is a guest endpoint that returns private data.

## 2. Put a shared secret in front of the integration endpoints

A decorator that checks a header before the method body runs:

```python
import frappe

def _require_bot_key():
    expected = frappe.conf.get("bot_api_key")
    if not expected:
        frappe.throw("Not configured", frappe.PermissionError)
    if frappe.get_request_header("X-Bot-Key") != expected:
        frappe.throw("Forbidden", frappe.PermissionError)
```

Call it at the top of every integration method, and **fail closed** — if the key is not configured, refuse. A guard that returns early when the secret is missing is a guard that does nothing on the one server where someone forgot to set it.

Compare with `hmac.compare_digest`, not `==`, so the comparison does not leak the key length or prefix through timing.

## 3. Stop publishing the desk to the internet

If the back office only needs to be reachable from the office and a VPN, say so in nginx:

```nginx
location /api/method/my_app {
    allow 203.0.113.10;      # the store host that pushes orders
    allow 100.64.0.0/10;     # the tailnet
    deny all;
    proxy_pass http://frappe-bench-frappe-web;
}
```

Then remove public access to `/app` and `/login` entirely and reach the desk over the VPN. The blast radius of a leaked password drops to nothing.

## 4. Lock down the WordPress side too

The store's REST routes that create products or change orders need the same treatment: a `permission_callback` that checks a shared secret, not `__return_true`.

```php
register_rest_route('shop/v1', '/update-order', [
    'methods'  => 'POST',
    'callback' => 'shop_update_order',
    'permission_callback' => function () {
        return hash_equals(get_option('shop_api_secret'), $_SERVER['HTTP_X_SHOP_KEY'] ?? '');
    },
]);
```

## 5. Rotate what has been shared

API keys pasted into a chat, a ticket or a screenshot are compromised. Rotate them, and check who holds a `System Manager` role — that role can create Server Scripts, and a Server Script runs Python on the server.

```bash
bench --site site.local execute frappe.client.get_list --kwargs '{"doctype":"User","filters":{"enabled":1},"fields":["name"]}'
```

Look for accounts with `System Manager` that are not actively used.

## 6. The check nobody runs

```bash
bench --site site.local execute frappe.get_all --args '["Server Script"]'
```

Server Scripts are code execution with a friendly UI. On a compromised or careless installation you will find them doing things nobody remembers authorising. Read every one.

## What to do first if you suspect a compromise

1. Disable the mechanism (the Server Script, the app, the user) — do not delete it, you want the evidence
2. Check `crontab -l` for both the bench user and root
3. Check for unexpected processes and outbound connections
4. Rotate every key that account could read
5. Only then start cleaning up

The order matters: deleting the script first tells the attacker you noticed and leaves you without the payload.
