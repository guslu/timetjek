# Security review notes

## Scope
- Focused on API/auth controllers, request validation, policies, and routing for time entry and auth flows.

## Commands run
- `ls`
- `find .. -name AGENTS.md -print`
- `rg -n "(eval\(|exec\(|shell_exec\(|system\(|passthru\(|unserialize\(|md5\(|sha1\(|DB::raw|\$request->all\(|\$request->input\(|\$request->get\(|File::|Storage::|move\(|upload|XSS|csrf|csrf)" app routes resources config`
- `ls app`
- `find app/Http -type f -maxdepth 4`
- `sed -n '1,200p' app/Http/Controllers/Api/TimeEntryController.php`
- `sed -n '1,200p' app/Services/TimeEntryService.php`
- `sed -n '1,200p' app/Policies/TimeEntryPolicy.php`
- `sed -n '1,200p' app/Http/Requests/TimeEntry/UpdateTimeEntryRequest.php`
- `sed -n '1,200p' app/Http/Requests/TimeEntry/ClockInRequest.php`
- `sed -n '1,200p' app/Http/Requests/TimeEntry/ClockOutRequest.php`
- `sed -n '1,200p' app/Http/Controllers/Auth/AuthenticatedSessionController.php`
- `sed -n '1,200p' app/Http/Controllers/Api/UserPasswordController.php`
- `sed -n '1,200p' routes/api.php`
- `sed -n '1,200p' app/Http/Resources/TimeEntryResource.php`
- `sed -n '1,200p' app/Http/Requests/Auth/LoginRequest.php`
- `sed -n '1,200p' app/Models/User.php`
- `sed -n '1,200p' routes/web.php`
- `sed -n '1,200p' routes/auth.php`
- `sed -n '1,200p' app/Http/Middleware/EnsureEmailIsVerified.php`
- `sed -n '1,200p' app/Http/Controllers/Auth/RegisteredUserController.php`
- `sed -n '1,200p' config/cors.php`
- `sed -n '1,200p' config/sanctum.php`

## Findings summary
- Registration and password reset routes do not include throttling middleware.
- Health endpoint is unauthenticated and intentionally unthrottled.
- Authenticated `/api/user` responses include `personal_number` because it is not hidden on the User model.
