# События

----------

### Frontend Controller
 * `frontend.requested [string $uri]`
 * `frontend.found [FrontPage $page]`
 * `frontend.not_found [string $uri]`

### Settings Controller
 * `backend.settings.validate [array $settings]`
 * `backend.settings.save [array $settings]`

----------

# События в шаблонах

### pages/create
 * `view.page.create`
 
### pages/edit
 * `view.page.edit.before [KodiCMS\Pages\Model\Page $page]`
 * `view.page.edit [KodiCMS\Pages\Model\Page $page]`

### backend/navbar
 * `view.navbar.left`
 * `view.navbar.right.before`
 * `view.navbar.right.after`

### backend/navigation
 * `view.menu [KodiCMS\CMS\Navigation\Section $navigation]`

### system/about
 * `view.system.about`

### auth/login
 * `view.login.form.header`
 * `view.login.form.footer`
 * `view.login.form.after`

### auth/password
 * `view.password.form.footer`
 
### user/profile
 * `view.user.profile.information`

### user/edit
 * `view.user.edit.form.password [KodiCMS\Users\Model\User $user]`
 * `view.user.edit.form.bottom [KodiCMS\Users\Model\User $user]`

### user/create
  * `view.user.create.form.password`
  * `view.user.create.form.bottom`

### page/part
 * `view.page.part.controls`
 * `view.page.part.options`

### system/settings
 * `view.settings.top`
 * `view.settings.bottom`