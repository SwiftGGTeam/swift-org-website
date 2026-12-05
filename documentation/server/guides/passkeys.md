---
layout: page
title: 使用通行密钥实现无密码登录
---

在本教程中，我们将探索通行密钥（Passkey）。更具体地说，我们将探讨如何把 [Swift WebAuthn 库](https://github.com/swift-server/webauthn-swift)集成到服务端 Swift 应用中。使用通行密钥进行注册和身份验证的过程相当简单，但需要在客户端和服务器之间进行一些来回交互。因此，本教程分为两个独立的部分：通行密钥注册和通行密钥身份验证。

为了避免完全从零开始，也为了不让这篇博客文章变成一整本书，我准备了一个小型的起始项目，你可以[在这里下载](https://github.com/brokenhandsio/swift-webauthn-guide)。

今天我将向你展示一个独立的通行密钥登录的示例实现，不过也可以将 webauthn-swift 与现有的基于密码的登录集成在一起，以实现基于硬件的双因素认证（2FA）。

什么是通行密钥？别人已经把这个问题解释得很好了，何必重新造轮子呢？下面是来自 [passkeys.com](https://passkeys.com) 的一段引述：

> 通行密钥是在 Web 上进行身份验证的新标准。
> 通行密钥是一种比密码更安全、更简便的替代方案。借助通行密钥，用户可以使用生物识别传感器（例如指纹或面部识别）、PIN 码或图案登录应用和网站，从而不必再记忆和管理密码。

如果想进一步了解通行密钥及其工作原理，我推荐以下两个资源：

- 简介：[https://webauthn.guide](https://webauthn.guide/)
- 详细信息：[https://w3c.github.io/webauthn](https://w3c.github.io/webauthn/)
- Apple 开发者文档：[https://developer.apple.com/passkeys](https://developer.apple.com/passkeys/)

## 基础知识 {#fundamentals}

通行密钥已集成到我们的浏览器中，浏览器提供了一个 JavaScript API，可用于触发通行密钥提示框。

*Safari 通行密钥提示框：*
![Safari 浏览器提示使用通行密钥的截图](/assets/images/server-guides/safari_passkey_prompt.png)


*另一个示例——1Password 提示框：*
![Safari 浏览器通过 1Password 扩展提示使用通行密钥的截图](/assets/images/server-guides/1password_passkey_prompt.png)

这两个提示框是调用 `navigator.credentials.create(...)` 和 `navigator.credentials.get(...)` 的结果。

为了更好地理解，我们来快速试用一下这个 API。在新标签页中打开 [Swift.org](/)，打开浏览器的开发者面板并切换到 JavaScript 控制台。创建以下变量：

```js
const publicKeyCredentialCreationOptions = {
    challenge: Uint8Array.from(
        "randomStringFromServer", c => c.charCodeAt(0)),
    rp: {
        name: "Swift",
        id: "swift.org",
    },
    user: {
        id: Uint8Array.from(
            "UZSL85T9AFC", c => c.charCodeAt(0)),
        name: "me@example.com",
        displayName: "FooBar",
    },
    pubKeyCredParams: [{alg: -7, type: "public-key"}],
    authenticatorSelection: {
        authenticatorAttachment: "cross-platform",
    },
    timeout: 60000,
    attestation: "direct"
};
```

别担心，你不必理解其中的内容。事实上，Swift WebAuthn 库会自动为你创建它。现在，使用我们刚刚创建的 `publicKeyCredentialCreationOptions` 调用通行密钥 API，就会提示你创建一个新的通行密钥：

```js
const credential = await navigator.credentials.create({
    publicKey: publicKeyCredentialCreationOptions
});
```

## 第一幕——设置 {#act-1---setup}

### 设置依赖方 {#setting-up-the-relying-party}

如果你还没有下载[演示项目](https://github.com/brokenhandsio/swift-webauthn-guide)，现在就应该下载它。其中有一个 `starter` 项目和一个 `final` 项目。打开 starter 项目，并将 Swift WebAuthn 库添加到你的 `Package.swift` 中：

```swift
dependencies: [
    // ...
    .package(url: "https://github.com/swift-server/webauthn-swift.git", from: "1.0.0-alpha")
],

// ...

targets: [
    .target(
        name: "App",
        dependencies: [
            // ...
            .product(name: "WebAuthn", package: "webauthn-swift")
// ...
]
```

首先，你需要创建一个 `WebAuthnManager` 实例，它是 Swift WebAuthn 库的核心。WebAuthn 库可以与任何服务端 Swift 框架配合使用，但本教程将使用 Vapor。使用 Vapor 时，你可以为 `Request` 扩展一个 `webAuthn` 属性，这样我们就可以在路由处理程序中轻松访问它。将以下代码添加到一个名为 `Request+webAuthn.swift` 的新文件中：

```swift
import Vapor
import WebAuthn

extension Request {
    var webAuthn: WebAuthnManager {
        WebAuthnManager(
            config: WebAuthnManager.Config(
                // 1
                relyingPartyID: "localhost",
                // 2
                relyingPartyName: "Vapor Passkey Tutorial",
                // 3
                relyingPartyOrigin: "http://localhost:8080"
            )
        )
    }
}
```

这里我们配置了 3 项内容：
1. `relyingPartyID` 仅根据可以访问你的应用的域名（而不是协议、端口或路径）来标识你的应用。所有创建的通行密钥的作用域都会限定在这个标识符上。这意味着在 `example.org` 上创建的通行密钥只能在同一个域名上使用。指定像 `auth.example.org` 这样的子域名时，也会允许来自 `dev.auth.example.org` 等域名的通行密钥，但不允许来自 `login.example.org` 的通行密钥。这可以防止其他网站与任意的通行密钥进行交互。不过，这也意味着如果你将来想更换域名，所有用户都需要重新创建他们的通行密钥！
2. `relyingPartyName` 只是在注册或登录时向用户显示的友好名称。
3. `relyingPartyOrigin` 的作用与依赖方 id 类似，但它[充当额外的一层保护](https://w3c.github.io/webauthn/#sctn-validating-origin)。这里我们需要指定完整的源（origin）。在我们的例子中，它是协议 `https://` + 依赖方 id + 端口 `:8080`

🚨 务必在 `localhost` 而不是 `127.0.0.1` 上运行你的应用，因为*某些*浏览器的 WebAuthn 实现、密码管理器和身份验证器只能在“有效”的域名下工作。使用 Vapor 时，你可以通过 `--hostname localhost` 来实现这一点：
```bash
swift run App serve --hostname localhost
```

很好，这就是我们开始所需的全部内容。


## 第二幕——注册 {#act-2---registration}

从 UI 的角度来看，我们只需要三个组件：两个按钮和一个用于输入用户名的文本框！不需要密码框……毕竟这正是我们来这里的目的！我们先用 HTML 快速构建一个注册表单。将以下表单插入到 `Resources/Views/index.leaf` 中 `<!-- Form -->` 的后面：

```html
<form id="registerForm">
    <input id="username" type="text" />
    <button type="submit">Register</button>
</form>
```

现在，应用应该会在 http://localhost:8080/ 返回一个空白的 HTML 表单。


### 提前规划 {#planning-ahead}

在开始编写业务逻辑之前，我们先列出需要做的事情：
1. 当用户点击 “Register” 按钮时，我们会通知服务器有一个新的注册尝试。
2. 服务器会汇总一些信息，并将它们发送回客户端（浏览器）。
3. 客户端获取这些信息，并将其传入 JavaScript 函数 `create(parseCreationOptionsFromJSON(...))`，该函数会触发通行密钥提示框。这个函数的返回值就是我们全新的通行密钥！太棒了！
4. 最后，我们将新的通行密钥发送回服务器，对其进行验证，并将其持久化到数据库中。

这听起来工作量很大，但实际上相当简单。

### 让 `<form>` 动起来 {#bringing-form-to-life}

好了，我们从第一步开始。在上一步的 `</form>` 结束标签之后添加以下代码：

```html
<script type="module">
  // import WebAuthn wrapper
  import { create, parseCreationOptionsFromJSON } from 'https://cdn.jsdelivr.net/npm/@github/webauthn-json@2.1.1/dist/esm/webauthn-json.browser-ponyfill.js';

  // Get a reference to our registration form
  const registerForm = document.getElementById("registerForm");

  // Listen for the form's "submit" event
  registerForm.addEventListener("submit", async function(event) {
    event.preventDefault();

    // Get the username
    const username = document.getElementById("username").value;

    // Send request to server
    const registerResponse = await fetch('/register?username=' + username);

    // Parse response as json and pass into wrapped WebAuthn API
    const registerResponseJSON = await registerResponse.json();
    const passkey = await create(parseCreationOptionsFromJSON(registerResponseJSON));
  });
</script>
```

首先，我们添加了一个由 GitHub 开发的第三方脚本，它在原始的 WebAuthn API `navigator.credentials.create` 和 `navigator.credentials.get` 之上添加了易于使用的封装。这只是为了方便，并不是必需的！如果你不想使用它，就必须自行反序列化 `registrationOptions` 的一些属性，因为原始 API 需要一些“原始”字节数组。使用这个封装，我们只需直接传入服务器返回的 JSON 响应即可——非常简洁！官方的 WebAuthn API [将来会原生支持这一功能](https://w3c.github.io/webauthn/#sctn-parseCreationOptionsFromJSON)，但目前我们还得依赖 GitHub 的 “webauthn-json” 库。

我们的脚本会监听表单的 `submit` 事件。提交时，它会向后端发送一个 `/register` 请求，并将 JSON 响应传给 `create(parseCreationOptionsFromJSON(...))`，从而触发浏览器的通行密钥提示框。

如果用户成功响应了提示框，我们就会在 `const passkey` 中得到一个全新的通行密钥。稍后我们会将这个通行密钥发送到服务器并进行验证。在服务器端，我们还需要添加刚才在 JavaScript 代码中调用的端点。在 Vapor 应用中，你需要在 `routes.swift` 中注册一个新路由：

```swift
app.get("register") { req in
    // Create and login user
    let username = try req.query.get(String.self, at: "username")
    let user = User(username: username)
    try await user.create(on: req.db)
    req.auth.login(user)

    // Generate registration options
    let options = req.webAuthn.beginRegistration(user:
        .init(
            id: try [UInt8](user.requireID().uuidString.utf8),
            name: user.username,
            displayName: user.username
        )
    )

    // Also pass along challenge because we need it later
    req.session.data["registrationChallenge"] = Data(options.challenge).base64EncodedString()

    return CreateCredentialOptions(publicKey: options)
}
```

在 `/register` 上，这段代码会创建一个新用户，并使用新创建的用户调用 `beginRegistration` 函数。这会给我们一组选项，我们将其发送回客户端。此外，我们将质询（challenge）存储在 cookie 中，因为稍后验证新的通行密钥时需要用到它。如果你检查返回的选项，就会发现它们正是你在这篇博客文章开头时手动输入到浏览器 JavaScript 控制台中的选项！

WebAuthn API 要求这些选项位于一个名为 `publicKey` 的属性中。这就是为什么我们返回的是一个 `CreateCredentialOptions` 实例——一个尚不存在的类型。所以，我们来创建这个类型，并让它遵循 `AsyncResponseEncodable`，以便能在 Vapor 路由处理程序中轻松返回它：

```swift
struct CreateCredentialOptions: Encodable, AsyncResponseEncodable {
    let publicKey: PublicKeyCredentialCreationOptions

    func encodeResponse(for request: Request) async throws -> Response {
        var headers = HTTPHeaders()
        headers.contentType = .json
        return try Response(status: .ok, headers: headers, body: .init(data: JSONEncoder().encode(self)))
    }
}
```

是时候试一试了：输入用户名并点击 “Register”，应该会触发提示框，要求你创建一个新的通行密钥！但之后什么也不会发生。我们来解决这个问题！

### 验证并持久化通行密钥 {#verifying-and-persisting-the-passkey}

浏览器创建通行密钥后，我们需要将它发送到服务器，验证一切是否顺利，并将它持久化到某个地方。

首先，我们将通行密钥发送到服务器。在 JavaScript 代码中，在 `registerForm` 事件监听器里的 `const passkey = await create(parseCreationOptionsFromJSON(registerResponseJSON));` 下方添加以下代码：

```js
const createPasskeyResponse = await fetch('/passkeys', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(passkey)
});
```

在服务器上，我们首先获取要为其注册通行密钥的用户。然后从请求体中解码通行密钥并进行验证。如果一切顺利，就可以将通行密钥持久化到数据库中。在一个新的 `POST /register` 端点中添加以下逻辑：

```swift
// Example implementation for a Vapor app
app.post("register", use: { req in
    // Obtain the user we're registering a credential for
    let user = try req.auth.require(User.self)

    // Obtain the challenge we stored for this session
    guard let challengeEncoded = req.session.data["registrationChallenge"],
        let challenge = Data(base64Encoded: challengeEncoded) else {
        throw Abort(.badRequest, reason: "Missing registration challenge")
    }

    // Delete the challenge to prevent attackers from reusing it
    req.session.data["registrationChallenge"] = nil

    // Verify the credential the client sent us
    let credential = try await req.webAuthn.finishRegistration(
        challenge: [UInt8](challenge),
        credentialCreationData: req.content.decode(RegistrationCredential.self),
        confirmCredentialIDNotRegisteredYet: { _ in true}
    )

    try await Passkey(
        id: credential.id,
        publicKey: credential.publicKey.base64URLEncodedString().asString(),
        currentSignCount: credential.signCount,
        userID: user.requireID()
    ).save(on: req.db)

    return HTTPStatus.ok
})
```

恭喜，你刚刚实现了通行密钥注册！现在，输入用户名并点击 “Register” 后应该会将你重定向到一个私有页面。通行密钥现在也应该会出现在你的数据库中（在 passkeys 表里）。

## 第二幕——登录 {#act-2---log-in}

现在我们有了通行密钥，就可以用它来登录了。这个过程与注册过程非常相似，只是我们不需要用户名输入框。我们从前端开始。在 `Resources/Views/index.leaf` 中的注册表单下方添加一个新的 HTML 表单：

```html
</form>
<!-- End of registration form -->

<form id="loginForm">
    <button type="submit">Login</button>
</form>
```

接下来，我们需要从 GitHub 的 WebAuthn 封装中再导入两个辅助函数。更新 `<script>` 标签中的 import 语句，加入 `get` 和 `parseRequestOptionsFromJSON`：

```js
import { create, get, parseCreationOptionsFromJSON, parseRequestOptionsFromJSON } from 'https://cdn.jsdelivr.net.....
```

在脚本末尾添加以下代码：
```js
// ...
//     location.href = "/private";
// });

// Get a reference to our login form
const loginForm = document.getElementById("loginForm");

// Listen for the form's "submit" event
loginForm.addEventListener("submit", async function(event) {
  event.preventDefault();
  // Send request to Vapor app
  const loginResponse = await fetch('/login');
  // Parse response as json and pass into wrapped WebAuthn API
  const loginResponseJSON = await loginResponse.json();
  const loginAttempt = await get(parseRequestOptionsFromJSON(loginResponseJSON));
});
```

与注册类似，我们监听表单的 `submit` 事件。提交时，我们向后端发送一个 `/login` 请求。响应中包含一些选项和一个随机生成的质询。将这些数据传给 `get(parseRequestOptionsFromJSON(...))` 时，浏览器会提示用户使用通行密钥登录。成功后，质询将由通行密钥进行签名。我们会在第二个请求中将这个已签名的质询发送回服务器。在 `const loginAttempt = await get(parseRequestOptionsFromJSON(loginResponseJSON));` 之后添加以下代码：

```js
// Send passkey to Vapor app
const loginAttemptResponse = await fetch('/login', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(loginAttempt)
});

// Redirect to private page
location.href = "/private";
```

这会将带有已签名质询的登录尝试发送到我们的服务器，如果一切顺利，就会将用户重定向到私有页面。我们来实现服务器端的部分。首先添加处理 `GET /login` 请求的端点，它返回选项和一个随机生成的质询：

```swift
app.get("login") { req in
    // Generate registration options
    let options = try req.webAuthn.beginAuthentication()
    // Also pass along challenge because we need it later
    req.session.data["authChallenge"] = Data(options.challenge).base64EncodedString()
    return RequestCredentialOptions(publicKey: options)
}
```

此外，我们将质询存储在 cookie 中，因为稍后验证通行密钥时需要用到它。现在运行服务器并点击 “Login”，应该会触发通行密钥提示框。如果你之前注册过，它还会显示你的用户名（如果你注册了多个账户，则会显示一个用户名列表）。但是，如果你尝试确认提示框，就会发现什么也没有发生。

最后一步是在 `POST /login` 端点中验证登录尝试。首先添加该端点，并从用户的会话中取出质询：

```swift
app.post("login") { req in
    // Obtain the challenge we stored on the server for this session
    guard let challengeEncoded = req.session.data["authChallenge"],
        let challenge = Data(base64Encoded: challengeEncoded) else {
        throw Abort(.badRequest, reason: "Missing authentication challenge")
    }

    req.session.data["authChallenge"] = nil
}
```

为了防止攻击者通过所谓的[重放攻击](https://en.wikipedia.org/wiki/Replay_attack)重复使用质询，我们会立即将它从会话中删除。为了验证登录尝试，我们首先从请求体中解码它，并尝试在数据库中找到对应的通行密钥。如果找到了通行密钥，就可以继续验证登录尝试。在 `req.session.data["authChallenge"] = nil` 下方添加以下代码：

```swift
let authenticationCredential = try req.content.decode(AuthenticationCredential.self)

guard let credential = try await Passkey.query(on: req.db)
    .filter(\.$id == authenticationCredential.id.urlDecoded.asString())
    .with(\.$user)
    .first() else {
    throw Abort(.unauthorized)
}

let verifiedAuthentication = try req.webAuthn.finishAuthentication(
    credential: authenticationCredential,
    expectedChallenge: [UInt8](challenge),
    credentialPublicKey: [UInt8](URLEncodedBase64(credential.publicKey).urlDecoded.decoded!),
    credentialCurrentSignCount: credential.currentSignCount
)
```

最后，如果 `webAuthn.finishAuthentication` 返回时没有抛出错误，我们就知道登录尝试成功了。现在，我们可以在调用 `req.webAuthn.finishAuthentication` 之后更新通行密钥的 `currentSignCount`、让用户登录并返回响应：

```swift
credential.currentSignCount = verifiedAuthentication.newSignCount
try await credential.save(on: req.db)

req.auth.login(credential.user)
return HTTPStatus.ok
```

恭喜，你刚刚实现了通行密钥登录！点击登录按钮并确认通行密钥提示框后，应该会将你重定向到一个私有页面。如果你想查看完整的实现，可以在[演示项目](https://github.com/brokenhandsio/swift-webauthn-guide)的 “final” 目录中找到。
