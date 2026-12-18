---
title: 'Tutorial: Use Microsoft Entra native authentication V2 in React - Microsoft identity platform | Microsoft Learn'
description: Run the React Next.js sample with the Microsoft Entra native authentication V2 JavaScript SDK for sign-up, sign-in, MFA, and password reset.
canonicalUrl: https://learn.microsoft.com/en-us/entra/identity-platform/tutorial-native-authentication-react
platformId: cfb9572e-2061-8e72-f094-5cff210fd453
locale: en-us
uhfHeaderId: MSDocsHeader-Entra
page_type: conceptual
author: adamstoffel
ms.author: adamstoffel
breadcrumb_path: /entra/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: /entra/identity-platform/developer-support-help-options
ms.service: identity-platform
manager: adamstoffel
ms.topic: tutorial
ms.date: 2026-12-16T00:00:00Z
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
document_id: 8c1afa0d-547e-8b4f-c5f3-e3fcb7b2b4e5
document_version_independent_id: 8c1afa0d-547e-8b4f-c5f3-e3fcb7b2b4e5
original_content_git_url: https://github.com/MicrosoftDocs/entra-docs-pr/blob/live/docs/identity-platform/tutorial-native-authentication-react.md
site_name: Docs
depot_name: MSDN.entra-docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: identity-platform/tutorial-native-authentication-react
moniker_range_name: ''
source_path: docs/identity-platform/tutorial-native-authentication-react.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/tutorial-native-authentication-react.md
---

# Tutorial: Use Microsoft Entra native authentication V2 in React - Microsoft identity platform

In this tutorial, you configure a React Next.js sample for Microsoft Entra native authentication with Microsoft Authentication Library (MSAL) for JavaScript. You follow sign-up, sign-in, multifactor authentication (MFA), and password-reset flows while keeping the authentication interface inside the application.

The sample shares result handling across its V2 flows. Review the tenant, application, and browser-transport prerequisites before you begin.

In this tutorial, you:

- Configure the React Next.js sample.
- Trace client initialization and shared result handling.
- Follow sign-up, sign-in, and MFA.
- Follow password reset and authentication-method registration.
- Run the sample and verify the enabled journeys.

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to external tenants.](../external-id/media/common/applies-to-yes.png) External tenants ([learn more](/en-us/entra/external-id/tenant-configurations))

**Authentication approach:** Embedded native authentication.

Important

The Native Authentication API V2 is in preview. The [Native Authentication API V1](reference-native-authentication-api-v1) remains generally available. See the [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) for legal terms that apply to preview features.

## Prerequisites

- An external tenant and public client application configured according to [Configure an application for native authentication](how-to-native-authentication-configure-app).
- The application ID, directory tenant GUID, and tenant-verified custom authentication domain.
- Familiarity with the [local cross-origin resource sharing (CORS) proxy implementation](how-to-native-authentication-cors-local#create-the-local-proxy).
- Node.js 20.9.0 or later, npm 10.x or later, and Git.
- Test accounts and a user flow configured for the methods you want to test. Prepare access to the offered email or SMS verification methods.
- Ports 3000 and 3001 available for the application and proxy.
- Familiarity with the [JavaScript SDK scenarios and result states](concept-native-authentication-javascript-sdk).

## Get and configure the sample

Install the dependencies defined by the sample and configure the local CORS proxy. Keep the proxy on your development computer, not shared hosting or production.

1. Clone the repository and open the React Next.js project:

    ```bash
    git clone https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples
    cd ms-identity-ciam-native-javascript-samples/typescript/native-auth/react-nextjs-sample
    ```
2. Install the sample dependencies:

    ```bash
    npm install
    ```
3. Open `src/config/auth-config.ts` and replace `Enter_the_Application_Id_Here` with your application ID.
4. Set the complete `auth.authority` value to `https://<tenant-verified-custom-domain>/<tenant-GUID>`, substituting your verified hostname and tenant GUID.
5. Replace the sample's `proxy.config.js` and `cors.js` with the implementations in **Create the local proxy** in the local CORS proxy guide. Use the same custom domain and tenant GUID as `auth.authority`. Set `allowedOrigin` to `http://localhost:3000`.
6. Set `customAuth.authApiProxyUrl` to `http://localhost:3001/api` and save the file. Keep credentials and client secrets out of the browser configuration.

The sample's V2 start methods use the SDK's default scopes without custom claims. Its V1 challenge-type configuration doesn't select V2 methods.

## Trace the provider and result handler

The existing `AuthProvider` makes the initialized client and account available to the authentication components. The excerpts in this tutorial come from the sample's existing provider, flow components, and result handler. They aren't standalone components: keep the surrounding imports, state variables, form bindings, loading controls, and error handling.

1. Open `src/app/auth/AuthProvider.tsx`. Its initialization effect creates the client, restores the current account when available, and reports initialization errors. The `active` flag prevents updates after the effect has been deactivated:

    ```typescript
    useEffect(() => {
        let active = true;
    
        const initialize = async () => {
            try {
                const appInstance = await CustomAuthPublicClientApplication.create(customAuthConfig);
                if (!active) {
                    return;
                }
    
                setApp(appInstance);
                const accountResult = appInstance.getCurrentAccount();
                if (accountResult.isFailed()) {
                    setError(
                        accountResult.error?.errorData.errorDescription ||
                            "An error occurred while reading the current account.",
                    );
                }
                if (accountResult.isCompleted()) {
                    setAccount(accountResult.data);
                }
            } catch (caughtError) {
                if (active) {
                    setError(getThrownErrorMessage(caughtError));
                }
            } finally {
                if (active) {
                    setLoading(false);
                }
            }
        };
    
        void initialize();
        return () => {
            active = false;
        };
    }, []);
    ```
2. Follow `useAuth()`. It exposes the initialized client, account, loading state, and errors to components inside `AuthProvider`.
3. Open `src/app/auth/v2/V2AuthEntryFlow.tsx`. Its `startV2AuthFlow()` calls the selected flow's start helper, checks for failure, and returns an active flow containing `initialResult`. The `V2AuthEntryFlow` component renders the selected flow.
4. Follow that flow component's initialization effect. It calls `handleResult(initialResult)` before processing later user interactions.
5. Open `src/app/auth/v2/utils/handleV2Result.ts`. Each flow supplies callbacks for its active state, errors, inputs, resend timing, completion, and sign-in continuation. In `V2SignUpFlow.tsx`, this callback keeps those updates in the sign-up flow:

    ```typescript
    const handleResult = useCallback(async function processResult(
        result: V2FlowResult,
        operation?: V2ResultOperation,
    ): Promise<void> {
        await handleV2Result(result, {
            flow: "signUp",
            setState: setSignUpState,
            setError,
            setFieldErrors,
            clearInputs: () => {
                setCode("");
                setAttributeValues({});
            },
            startResendCountdown: () => setResendCountdown(30),
            stopResendCountdown: () => setResendCountdown(0),
            complete,
            continueSignIn: async (state) => {
                setSignUpState(state);
                await processResult(await state.signIn(), { type: "submit", state });
            },
        }, operation);
    }, [complete]);
    ```
6. Follow `utils/getV2ErrorMessage.ts` in the V2 directory. In the shared handler's `failed` branch, these helpers map SDK failures to messages and field errors:

    ```typescript
    const presentation = getV2ErrorPresentation(result.error);
    let message = formatV2ErrorPresentation(presentation);
    context.setFieldErrors?.(getV2FieldErrors(presentation));
    ```

    Retryable failures retain the form. Sign-up attribute errors during attribute submission or new-account code verification require restarting sign-up.
7. Trace the handler's `completed` case. It passes account data to the flow's completion callback instead of treating an intermediate challenge as completed authentication. The sign-up callback updates its state, clears inputs, and notifies the parent:

    ```typescript
    const complete = useCallback((state: CompletedStateV2, account?: CustomAuthAccountData) => {
        setSignUpState(state);
        setCode("");
        setAttributeValues({});
        setFieldErrors({});
        setResendCountdown(0);
        onCompletedRef.current(account);
    }, []);
    ```

Continue a journey through its returned state instead of creating a new client for every operation. Keep V1 and V2 active states separate.

## Follow sign-up and existing-account verification

The sign-up flow requests a password or profile attributes only when the returned state requires them.

1. Open `src/app/auth/v2/V2SignUpFlow.tsx`. Its `handleResult()` supplies `flow: "signUp"` to the shared handler.
2. Find `startV2SignUp()`, which starts sign-up with the username from the initial credentials:

    ```typescript
    export function startV2SignUp(app: AuthFlowProps["app"], credentials: InitialCredentials) {
        return app.signUpV2({
            username: credentials.username,
        });
    }
    ```
3. Follow `AttributesRequiredStateV2` to `handleAttributesSubmit()`. After checking that `signUpState` is the attribute state, the handler builds the requested profile attributes from nonempty values and submits them:

    ```typescript
    const result = await signUpState.submitAttributes(buildAttributes(attributeValues));
    await handleResult(result, { type: "submitAttributes", state: signUpState });
    ```
4. Compare `PasswordRequiredStateV2` with `ExistingAccountPasswordRequiredStateV2`. The first uses `requestedPasswordAttribute` for a new-password field; the second requests the existing account's current password. After checking for either state, `handlePasswordSubmit()` submits the password and processes the result:

    ```typescript
    const result = await signUpState.submitPassword(password);
    await handleResult(result, { type: "submit", state: signUpState });
    ```
5. If existing-account sign-up returns `AuthMethodSelectionRequiredStateV2`, the flow renders `V2AuthMethodFlow`. That component shows `state.methods` and calls `selectAuthMethod(method)` with the selected method, as shown in the sign-in section. Process its result before presenting a password or email-code prompt.
6. Follow `CodeRequiredStateV2` and `ExistingAccountCodeRequiredStateV2` to `handleCodeSubmit()`. The handler checks for either code state and identifies the submission to the result handler:

    ```typescript
    const result = await signUpState.submitCode(code);
    await handleResult(result, { type: "submitCode", state: signUpState });
    ```
7. Follow `handleResendCode()`. It reacquires the active code state before requesting another code and updating the resend countdown:

    ```typescript
    const result = await signUpState.resendCode();
    await handleResult(result, { type: "resend", state: signUpState });
    ```
8. Find the `continueSignIn` callback in the sign-up result context. When `signInContinuation` is returned after account creation, it calls `state.signIn()` without replacement scopes or claims and processes the result. The sample also has a `continueSignIn()` function for retrying the active continuation:

    ```typescript
    const result = await continuationState.signIn();
    await handleResult(result, { type: "submit", state: continuationState });
    ```

Existing-account verification can complete sign-in directly, including required MFA or registration. Don't call `signIn()` again after `completed`; read account data only on completion.

## Follow sign-in, MFA, and registration

The sign-in flow handles primary verification and delegates shared authentication-method interactions to `V2AuthMethodFlow`.

1. Open `src/app/auth/v2/V2SignInFlow.tsx`. Its result context uses `flow: "signIn"`. Find the `startV2SignIn()` helper:

    ```typescript
    export function startV2SignIn(app: AuthFlowProps["app"], credentials: InitialCredentials) {
        return app.signInV2({
            username: credentials.username,
        });
    }
    ```
2. Follow `PasswordRequiredStateV2` to `handlePasswordSubmit()`. After checking the active sign-in state, it submits the password and processes the result:

    ```typescript
    const result = await signInState.submitPassword(password);
    await handleResult(result, { type: "submit", state: signInState });
    ```

    For `CodeRequiredStateV2`, `handleCodeSubmit()` verifies the primary code:

    ```typescript
    const result = await signInState.submitCode(code);
    
    await handleResult(result, { type: "submitCode", state: signInState });
    ```

    `handleResendCode()` requests another primary code:

    ```typescript
    const result = await signInState.resendCode();
    
    await handleResult(result, { type: "resend", state: signInState });
    ```
3. Open `src/app/auth/v2/V2AuthMethodFlow.tsx`. Its `handleMethodSubmit()` checks for `AuthMethodSelectionRequiredStateV2` and accepts only a method returned in `state.methods`:

    ```typescript
    const handleMethodSubmit = async (id: string) => {
        if (!(state instanceof AuthMethodSelectionRequiredStateV2)) {
            setError("Restart sign-in before selecting an authentication method.");
            return;
        }
    
        const method = state.methods.find((item) => item.id === id);
        if (!method) {
            setError("The selected verification method is no longer available.");
            return;
        }
    
        setError("");
        setLoading(true);
        try {
            const result = await state.selectAuthMethod(method);
            await handleResult(result, { type: "submit", state });
        } catch (caughtError) {
            setError(getThrownErrorMessage(caughtError));
        } finally {
            setLoading(false);
        }
    };
    ```
4. Follow `MFAVerificationRequiredStateV2` in the shared method component. `handleCodeSubmit()` checks the active verification state before submitting a challenge code:

    ```typescript
    const result = await state.submitChallenge(code);
    await handleResult(result, { type: "submitCode", state });
    ```

    `handleResendCode()` requests another challenge code instead of using the primary-code resend API:

    ```typescript
    const result = await state.resendChallenge();
    await handleResult(result, { type: "resend", state });
    ```
5. Follow `AuthMethodRegistrationRequiredStateV2`. `handleRegistrationMethodSubmit()` stores an offered method. After checking that method and the trimmed verification contact, `handleRegistrationSubmit()` requests registration:

    ```typescript
    const result = await state.selectAuthMethod(method, contact);
    await handleResult(result, { type: "submit", state });
    ```
6. Follow `AuthMethodVerificationRequiredStateV2`. The shared component uses the same `handleCodeSubmit()` and `handleResendCode()` challenge operations shown for MFA to verify the new contact or resend its activation code. Each result goes through the current flow's result context.

The verification form uses the returned `sentTo` and `codeLength`. Show only offered methods; SDK support doesn't enable an authentication method in the tenant.

## Follow password reset and continuation

The reset flow verifies the account before accepting a replacement password. It uses the same method-selection, MFA, and registration component as the other journeys.

1. Open `src/app/auth/v2/V2ResetPasswordFlow.tsx`. Its result context uses `flow: "resetPassword"` and supplies a sign-in continuation callback.
2. Find the `startV2ResetPassword()` helper:

    ```typescript
    export function startV2ResetPassword(app: AuthFlowProps["app"], username: string) {
        return app.resetPasswordV2({
            username,
        });
    }
    ```
3. Follow method selection through `AuthMethodSelectionRequiredStateV2`. The reset form passes a method from the returned list to `handleMethodSubmit()`, which checks the active state before requesting its challenge:

    ```typescript
    const result = await resetState.selectAuthMethod(method);
    await handleResult(result, { type: "submit", state: resetState });
    ```
4. Follow `CodeRequiredStateV2` to `handleCodeSubmit()`. The handler checks the active code state before verifying the entered code:

    ```typescript
    const result = await resetState.submitCode(code);
    await handleResult(result, { type: "submitCode", state: resetState });
    ```

    `handleResendCode()` reacquires that state and requests another code:

    ```typescript
    const result = await resetState.resendCode();
    await handleResult(result, { type: "resend", state: resetState });
    ```
5. Follow `handleNewPasswordSubmit()`. It accepts a new password only when `resetState` is `NewPasswordRequiredStateV2`, then processes the result in the reset flow:

    ```typescript
    const handleNewPasswordSubmit = async (newPassword: string) => {
        if (!(resetState instanceof NewPasswordRequiredStateV2)) {
            setError("Restart password reset before submitting a new password.");
            return;
        }
    
        setError("");
        setLoading(true);
        try {
            const result = await resetState.submitNewPassword(newPassword);
            await handleResult(result, { type: "submit", state: resetState });
        } catch (caughtError) {
            setError(getThrownErrorMessage(caughtError));
        } finally {
            setLoading(false);
        }
    };
    ```
6. Follow any returned MFA or registration step through `V2AuthMethodFlow` with the reset flow's state and callbacks.
7. Follow `continueSignIn`. It calls `signIn()` without arguments when `signInContinuation` is returned and processes the next result:

    ```typescript
    const result = await continuationState.signIn();
    await handleResult(result, { type: "submit", state: continuationState });
    ```

Prevent overlapping submissions and resends. Display safe failure messages without exposing passwords, verification codes, tokens, or authentication bodies.

## Run and verify the sample

Run the local proxy and application in separate terminals.

1. Start the local CORS proxy from the sample directory:

    ```bash
    npm run cors
    ```
2. In another terminal, start the Next.js development server from the sample directory:

    ```bash
    npm run dev
    ```
3. Open `http://localhost:3000` and select **V2**. Keep the application and proxy processes running while you test.
4. Enter a new test email address and select **Sign Up**. Complete the displayed password, code, and attribute requirements. Confirm that the sample continues sign-in and displays the account.
5. Repeat sign-up with an existing test account. If method selection appears, choose an offered method before completing its current-password or email-code challenge and any required MFA or registration.
6. Enter a test account's email address and select **Sign In**. Complete the offered primary verification, registration, and MFA requirements.
7. Enter the test account's email address and select **Reset Password**. Complete verification, submit a new password, and confirm sign-in after any additional challenges.
8. Try an invalid verification code. Confirm that a safe error is shown and that a retry or resend uses the active form.
9. For a user flow that collects profile attributes, test a service-rejected attribute during attribute submission or new-account code verification. Confirm that the sample asks you to restart sign-up rather than resubmit through the failed state. Correct the values in the restarted journey.
10. In browser developer tools, confirm that authentication requests use the local proxy at `http://localhost:3001`, including requests selected through returned links. Don't capture tokens or request bodies in screenshots or support output.

## Clean up the session

End the local test without deleting shared tenant configuration.

1. Sign out of the sample and close its browser tab. Signing out doesn't terminate other application or browser sessions.
2. Stop the Next.js development server and local proxy in their terminals. Keep your tenant and application registration.