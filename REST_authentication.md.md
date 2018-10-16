# **REST_authentication**

>
Security certificate
>

### Currently, apply for Authorization via User center - API management - Create Key.

### **`Important: User name and password are closely related to account security, so do not disclose them to others at any time. `**

1. Fill in notes and bind IP to apply for Access Key.
2. Limit times for request, `600` times per minute.
3. The Access Key validity period of unbound IP is `90` days, and Access Key that binds IP is valid for `365` days. Expired token will not be available, please reapply.
4. Authorization is Bearer Access Key when request.

### Return Token Example

```
 eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImFmNGNiOWU2OGFmYWNhMTYwZDUxNjI2YTYwNmJkZDRmMDFlYzJjYWQ4MTZhMDdhYWJiMDgzMTc5YmJiMjZhY2Q0ODE4ODNkNTVhNDM5NjA0In0.eyJhdWQiOiIyIiwianRpIjoiYWY0Y2I5ZTY4YWZhY2ExNjBkNTE2MjZhNjA2YmRkNGYwMWVjMmNhZDgxNmEwN2FhYmIwODMxNzliYmIyNmFjZDQ4MTg4M2Q1NWE0Mzk2MDQiLCJpYXQiOjE1MzE0NzY5MjIsIm5iZiI6MTUzMTQ3NjkyMiwiZXhwIjoxNTM0MDY4OTIyLCJzdWIiOiI0MjIiLCJzY29wZXMiOltdfQ.eIf_gdz7afKlkje7hBYK0iU7m43O4lM3X5rRT7e9acwUeIbiSRQb1TsRePpiEjO0suwVKNkupkYmRFOR1u_gxkwPFonxjOS88DKjJcUnI7TovJ9GN1rNglM4qq59H7-omznV6xERqU6Sg80nqkC2KWTSdus9Qps1iD0rf0aQIOPqRHXRJsV5Tf0LGVV8AL3ZaqJKUKfY6TejgDi7Cz4oNyyV9XsLgOu1lQ44sfsc8q94IWOMgmab4SYwSmnEI3iN54POeFkkPhVQaAg3Wj-8uKNyNI0EHA1MzGBBPllV9Vxt3ZxSe7qjBg8ofHd-XNPyVNOqoKkGxa-kgh6y0VmTDHMctNI_lUK4-riKp4bTJNEdaBod_7jXM2ADjUhIVpEwV1Ie8XkmEW4fkldSg7a7buHpbKz53DjYPq0gy3iFeGv3C2NVReyagjBpqzEkPph6_Br3kJxLTDHu-vxDdA316vlF2YaBon-634SDIrOSR0iWXPJ2QHSSljgy2WPMYSCck4uOXnt-Mip_349WzO9qhKNDSrAA4fNxKYoS-64hYzEPCjh7_lj9NGqFC46Ba6r0sQGrEX7VbjvQrRYf5elUmmd2NwUrPwsKk0T3XGzsnN7yOl0-UIfHmsoSxiMfDBe7DY42M6xq4BWetk0bH7vohq0T-fEIC5mCJVXMlRP1111
```