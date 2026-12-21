# Code Signing
<AppliesTo win mac />

Code signing is an essential part of application distribution. On Windows, applications without code signatures are likely to be flagged as viruses. On OSX, codesigning and Notarization is required before your application can be run by users.

On both platforms, signing needs to be performed by Velopack itself, this is because the Velopack binaries (such as Update and Setup) need to be signed at different points in the package build process.

## SmartScreen & Antivirus {#smartscreen}
On Windows, unsigned applications are frequently flagged by SmartScreen and antivirus software, and users may see a warning before they can run your app. The most reliable way to avoid this is to **code-sign** your application (see below), but signing alone is not always instant — SmartScreen warnings are driven by *reputation*, which builds up over time as more users run your signed binaries.

Here is the general rule of thumb for Windows Defender / SmartScreen warnings:
- You don't sign your code. You release MyApp-v1.exe. People get smart screen warnings for a while until the reputation on that file increases. You release MyApp-v2.exe. People get warnings again until MyApp-v2.exe builds up enough reputation.
- You sign your code with an OV certificate. You release MyApp-v1.exe. People get smart screen warnings for a while until the reputation on that certificate increases. You release MyApp-v2.exe. People don't get warnings because the certificate already has a good reputation. Eventually your certificate expires and it comes time to release MyApp-v47.exe. You renew your certificate, and people get warnings again until the new certificate builds up reputation.
- You sign your code with an EV (Extended Validation) certificate. People never get warnings, because EV certificates are granted instant SmartScreen reputation.

In short: code-sign, prefer an EV (or Azure Artifact Signing) certificate for instant reputation, and expect a short reputation-building period for OV certificates.

## Signing on Windows

### Acquiring a code signing certificate

#### Azure Artifact Signing

As of April 2024, the most effective way to code-sign your product is via [**Azure Artifact Signing**](https://azure.microsoft.com/products/artifact-signing) (formerly known as Azure Trusted Signing).

- Costs USD$10/mo (or USD$120/yr) which is on-par or cheaper than code signing certificates from other issuers.
- Full cloud solution / Does not require any physical hardware (HSM) shipped to you.
- Signing can be automated (eg. in your CI pipeline)
- Artifact Signing certificates get built-in instant reputation for smart-screen and defender.

Velopack has built-in support for Artifact Signing on Windows, Linux and macOS. See [Signing via Azure Artifact Signing](#signing-via-azure-artifact-signing) below for how to set it up.

#### Other certificate vendors

If you instead wish to purchase a code signing certificate from a different vendor, Microsoft lists the following trusted issuers [in their documentation](https://learn.microsoft.com/windows-hardware/drivers/dashboard/code-signing-cert-manage):

- [Certum](https://shop.certum.eu/data-safety/code-signing-certificates/certum-ev-code-sigining.html)
- [SSL.com](https://www.ssl.com/certificates/ev-code-signing/)
- [DigiCert](https://www.digicert.com/signing/code-signing-certificates)
- [Entrust](https://www.entrustdatacard.com/products/digital-signing-certificates/code-signing-certificates)
- [GlobalSign](https://go.microsoft.com/fwlink/p/?LinkId=620888)
- [IdenTrust](https://www.identrust.com/digital-certificates/trustid-ev-code-signing)
- [Sectigo (formerly Comodo)](https://sectigo.com/ssl-certificates-tls/code-signing)

There are also resellers which may have certificates from authorised issuers for lower prices, but the added risk is that you will get no official support for those certificates and identity verification procedures may be more convoluted.
    
:::warning
Note that since June 1, 2023 there [has been a policy change](https://knowledge.digicert.com/general-information/new-private-key-storage-requirement-for-standard-code-signing-certificates-november-2022), meaning it is no longer possible to download your code signing certificate. It must be either stored in an authorised cloud HSM or a USB HSM will be shipped to you. Many of these solutions will require manual steps and not be compatible with automation / CI. Please review carefully before purchasing.
:::

### Signing via Azure Artifact Signing {#signing-via-azure-artifact-signing}

[Azure Artifact Signing](https://learn.microsoft.com/azure/trusted-signing/overview) (formerly Trusted Signing) is a managed signing service from Microsoft and one of the most [cost effective](https://azure.microsoft.com/en-us/pricing/details/artifact-signing) ways to sign your application.

For detailed information on Azure Artifact Signing please refer to the [official documentation](https://learn.microsoft.com/azure/trusted-signing/).

:::note
Since Velopack 1.3, `vpk` signs with Azure Artifact Signing directly (no `signtool.exe`), so `--azureTrustedSignFile` works when packaging Windows apps on Windows, Linux and macOS. MSI installers can only be built (and therefore signed) on Windows. Older versions of Velopack use `signtool.exe` and the Artifact Signing dlib, and only support this option on Windows.
:::

1. First you will need to create an Azure account at: https://azure.microsoft.com/pricing/purchase-options/azure-account. This account will need to have an [active subscription](https://learn.microsoft.com/azure/cost-management-billing/manage/create-subscription#create-a-subscription).
0. Register the Azure Artifact Signing [resource provider](https://learn.microsoft.com/azure/azure-resource-manager/management/resource-providers-and-types). This can be done either in the Azure portal, or via the Azure CLI by following [these instructions](https://learn.microsoft.com/azure/trusted-signing/quickstart?tabs=registerrp-portal%2Caccount-portal%2Corgvalidation%2Ccertificateprofile-portal%2Cdeleteresources-portal#register-the-trusted-signing-resource-provider).
0. Create the Azure Artifact Signing resource by following [these instructions](https://learn.microsoft.com/azure/trusted-signing/quickstart?tabs=registerrp-portal%2Caccount-portal%2Corgvalidation%2Ccertificateprofile-portal%2Cdeleteresources-portal#create-a-trusted-signing-account). Note the name and region that you select, as you will use these values later for the `CodeSigningAccountName` and `Endpoint` values respectively, in the signing configuration JSON file.
0. Create an identity validation request by following [these instructions](https://learn.microsoft.com/azure/trusted-signing/quickstart?tabs=registerrp-portal%2Caccount-portal%2Corgvalidation%2Ccertificateprofile-portal%2Cdeleteresources-portal#create-an-identity-validation-request). This step must be done in the Azure Portal. The identity validation can either be done for an Organization or an Individual developer. This process may take a while as the identity information is verified by Microsoft. Return to these steps after the identity validation process is completed.
0. Create a certificate profile by following [these instructions](https://learn.microsoft.com/azure/trusted-signing/quickstart?tabs=registerrp-portal%2Caccount-portal%2Corgvalidation%2Ccertificateprofile-portal%2Cdeleteresources-portal#create-a-certificate-profile). There are multiple [trust models](https://learn.microsoft.com/azure/trusted-signing/concept-trusted-signing-trust-models) that are supported. The Public Trust model is the most common and is suitable for most applications. Note the name of the certificate profile as you will use this value later as the `CertificateProfileName` in the signing configuration JSON file.
0. Setup authentication with Azure Artifact Signing. `vpk` uses the common [DefaultAzureCredential](https://learn.microsoft.com/dotnet/api/azure.identity.defaultazurecredential?view=azure-dotnet) class for authenticating with Azure. This class supports authenticating in a variety of ways, including environment variables, managed identity and the Azure CLI. After installing the Azure CLI, run `az login`. If you are running inside of [GitHub Actions](https://github.com/marketplace/actions/azure-login) or [Azure DevOps](https://learn.microsoft.com/azure/devops/pipelines/tasks/reference/azure-cli-v2?view=azure-pipelines) there is built in support that handles performing the needed authentication. The identity you sign in with needs the *Artifact Signing Certificate Profile Signer* role (formerly *Trusted Signing Certificate Profile Signer*) on the account or certificate profile.
0. Create signing metadata JSON file. This file has three required parameters. The file should look like this:
   ```json
   {
     "Endpoint": "<Artifact Signing account endpoint>",
     "CodeSigningAccountName": "<Artifact Signing account name>",
     "CertificateProfileName": "<Certificate profile name>"
   }
   ```
   The values from each of these can be found in the steps above where you created the Azure Artifact Signing resource, and the certificate profile. Though not required, this is often named as `metadata.json`. This is the same file format used by Microsoft's [signtool integration](https://learn.microsoft.com/azure/trusted-signing/how-to-signing-integrations#create-a-json-file), and the following optional properties are also supported:
   - `ExcludeCredentials`: a list of credential types to skip when authenticating (e.g. `["ManagedIdentityCredential", "EnvironmentCredential"]`).
   - `AccessToken`: a pre-acquired access token to use instead of `DefaultAzureCredential` (e.g. from `az account get-access-token --resource https://codesigning.azure.net`).
   - `CorrelationId`: an identifier that is attached to each signing request.
0. Pass the metadata JSON file to `vpk pack` using `--azureTrustedSignFile <path to json file>`. `vpk` will sign your application binaries, `Setup.exe`, and the MSI (if you are building one), and timestamp each signature using `http://timestamp.acs.microsoft.com`. Files which are already signed (for example, signed third party dependencies) are left as-is.

### Signing via `signtool.exe`
Usually signing is accomplished via `signtool.exe`. If you already use this tool to sign your application, you can just pass your sign parameters straight to Velopack (minus the 'sign' command).

For example, if your signing command before was:
```cmd
signtool.exe sign /td sha256 /fd sha256 /f yourCert.pfx /tr http://timestamp.comodoca.com
```

Then now with `--signParams` it would be:
```cmd
vpk pack ... --signParams "/td sha256 /fd sha256 /f yourCert.pfx /tr http://timestamp.comodoca.com"
```

:::tip
You should always pass absolute paths in your signing arguments, as there is no guarantee that signtool will be run in the same working directory as vpk.
:::

If you are new to using `signtool.exe`, you can check the [command line reference here](https://learn.microsoft.com/dotnet/framework/tools/signtool-exe). I recommend getting signing working on a single binary first, using `signtool.exe`, before trying to get things working with the Velopack CLI.

If you are using a USB / HSM and have the following signing error `Error: SignerSign() failed." (-2147023673/0x800704c7)`, this means that you are missing a password / unlock token. This can be added to your signing command with the `/csp /k` parameters. [[Read more]](https://stackoverflow.com/questions/17927895/automate-extended-validation-ev-code-signing-with-safenet-etoken/54439759#54439759)

:::warning
Take care when providing parameters with spaces. You must wrap anything containing spaces with quotes and escape with a backslash. For example, `--signParams "/n \"My Cert Name\""`. If you are using an MSBuild `<Exec>` task or similar, you will need to use `&quot;` instead.
:::

By default, Velopack will sign 10 files per call to `signtool.exe`, to speed up signing and reduce the number of times you need to interact with the console if you are using some kind of interactive signing method. This can be disabled with the `--signParallel 1` argument.

### Custom signing commands and tools
If you have more advanced signing requirements, such as a custom signing tool (eg. `AzureSignTool.exe`), then you can provide a command template instead, where `{{file}}` is the binary that Velopack will substitute and sign:

```cmd
vpk pack ... --signTemplate "AzureSignTool.exe sign ... {{file}}"
```
The above will sign one file at a time, but if your signing tool supports batch signing multiple files at a time, you can specify `{{file...}}` instead.

## Cross Platform Signing
Since Velopack 1.3, [Azure Artifact Signing](#signing-via-azure-artifact-signing) via `--azureTrustedSignFile` is supported on Linux and macOS without any additional tools. If you are using another certificate vendor, or an older version of Velopack, you can use a third party tool with `--signTemplate`.

[JSign](https://ebourg.github.io/jsign/) is a versatile code signing tool that runs on Linux, macOS and Windows. It supports a wide range of signing algorithms and timestamping services.

To use it with Velopack and Azure Artifact Signing do the following:
1. Follow the steps above to setup [Azure Artifact Signing](#signing-via-azure-artifact-signing)
0. Download the latest version of JSign from https://ebourg.github.io/jsign/#files
0. Install the [Azure CLI](https://learn.microsoft.com/cli/azure/) and login with `az login`
0. Get an [access token](https://learn.microsoft.com/cli/azure/account?view=azure-cli-latest#az-account-get-access-token) by running `az account get-access-token --resource https://codesigning.azure.net`
0. Use the `--signTemplate` option to sign your files.

```sh
vpk pack ... --signTemplate "jsign --storetype TRUSTEDSIGNING --keystore <region> --storepass <api-access-token> --alias <account>/<profile> {{file}}"
```

## Signing & Notarizing on OSX
Codesigning and Notarization is required before your application can be run by users, therefore it is a required step before deploying your application.

### Creating code signing certificates
1. First, you will need to create an account at https://developer.apple.com, pay the annual developer fee, and accept any license agreements. 
0. Navigate to your certificates: https://developer.apple.com/account/resources/certificates
0. Click the (+) icon to create new certificates. You need to create both a `Developer ID Installer` and a `Developer ID Application` certificate for distribution of Velopack apps outside the Mac App Store. 
   ![apple certificate list](/images/apple_certificate_list.png)
0. Open both certificates by clicking on them, press Download, and then double click the ".cer" file to install it to your local keychain.

:::warning
If your certificates show as untrusted in Keychain Access, or you receive a warning like **"Warning: unable to build chain to self-signed root for signer "Developer ID Application: YourName"**,
you are probably missing a development certificate on your machine which can be downloaded from here: https://www.apple.com/certificateauthority/
:::

### Setting up a NotaryTool profile
1. Create an app-specific password: https://support.apple.com/en-us/102654. You will only be shown this password once, so save or write it down somewhere.
0. Find your apple team ID: https://developer.apple.com/account#MembershipDetailsCard
0. Store your Apple account credentials to a new NotaryTool profile:
   ```sh
   xcrun notarytool store-credentials \
       --apple-id "yourapple@account.com" \
       --team-id "your-located-team-id" \
       --password "your-generated-app-specific-password" \
       "your-local-profile-name-here"
   ```

#### Using an App Store Connect API key {#notarytool-api-key}
Instead of an Apple ID and app-specific password, a NotaryTool profile can use an App Store Connect API key. This is a good choice for teams and CI, because your releases do not depend on one person's Apple ID.

1. Go to [Users and Access > Integrations > App Store Connect API](https://appstoreconnect.apple.com/access/integrations/api) and open the "Team Keys" tab. You need to be an Account Holder or Admin to create a team key.
0. Generate a new key with `Developer` access. Use a team key rather than an individual key, because Apple's documentation says that [individual keys can't be used with `notarytool`](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api).
0. Download the `.p8` private key and store it somewhere safe, as you can only download it once. Also note the Key ID, and the Issuer ID shown above the list of keys.
0. Store the API key to a new NotaryTool profile:
   ```sh
   xcrun notarytool store-credentials \
       --key "path/to/AuthKey_XXXXXXXXXX.p8" \
       --key-id "your-key-id" \
       --issuer "your-issuer-id" \
       "your-local-profile-name-here"
   ```

The profile is used in exactly the same way as one created with an Apple ID, so there is nothing else to change in your `pack` command.

### Putting it all together
Now that you have your NotaryTool profile and code signing certificates installed, you can add the following parameters to your `pack` command:

```sh
vpk pack \
    ... \
    --signAppIdentity "Developer ID Application: Your Name" \
    --signInstallIdentity "Developer ID Installer: Your Name" \
    --notaryProfile "your-local-profile-name-here"
```

When these parameters are specified and valid, Velopack will automatically code sign and notarize your application and installer packages.

:::tip
Velopack will use `codesign` and `xcrun notarytool` to sign and notarize your application. By default they will use the default keychain on your device to discover certificates and the notary profile.
If you would like to use a different keychain, you must install your certificates and create your notary profile on that keychain and use the Velopack `--keychain {path}`
argument to specify that Velopack should discover certificates from a non-default keychain.
<hr />
If you do not provide an entitlements file for hardened runtime, one suitable for most dotnet apps will be provided for you automatically. If your app requires
special entitlements and the defaults are not suitable, you should supply your own signing entitlements using `--signEntitlements {path}`. Note that the macOS App
Sandbox entitlement (`com.apple.security.app-sandbox`) is **not** supported by Velopack — see the [macOS limitations note](operating-systems/macos.mdx) for details.
<hr />
By default Velopack performs a "deep" signing of all binaries inside your bundle. If you would prefer to pre-sign your own binaries and have Velopack skip them,
you can pass `--signDisableDeep`.
<hr />
Even though your certificate may appear as `Developer ID Application: Your Name (TeamName)` in Keychain Access, you should not specify the team name as a part of
your `--signAppIdentity` or `--signInstallIdentity` arguments. Your certificate should just be `Developer ID Application: Your Name` with no team.
:::

### Automate signing in CI/CD (Github Actions)
It is also possible to store your certificates and notary credentials as Action Secrets and sign your code during CI builds.

<Tabs groupId="ci" queryString>
<TabItem value="github" label="Github Actions">
1. Launch Keychain Access and open the "My Certificates" pane.

0. Select each certificate (one at a time), right click and select "Export". Save as a p12 file and make note of the password. You can use the same password for both certificates.
   :::tip
   If you can't see the export option, or exporting as a `.p12` is disabled, you may need to change which keychain or tab you are viewing. You should be on the "My Certificates" tab. 
   See https://stackoverflow.com/questions/15662377/unable-to-export-apple-production-push-ssl-certificate-in-p12-format for more information.
   :::

0. Copy the contents of the certificate to clipboard as base64, example:
   ```sh
   base64 -i CERT.p12 | pbcopy
   ```

0. Create 7 [Github Secrets](https://docs.github.com/actions/security-guides/using-secrets-in-github-actions) for your Actions workflows
   - `BUILD_CERTIFICATE_BASE64` (b64 of your app cert)
   - `INSTALLER_CERTIFICATE_BASE64` (b64 of your installer cert)
   - `P12_PASSWORD` (password for the certificates)
   - `APPLE_ID` (your apple username)
   - `APPLE_PASSWORD` (your app-specific password from the notary step above)
   - `APPLE_TEAM` (your team id from the notary step above)
   - `KEYCHAIN_PASSWORD` (can be any random string, will be used to create a new keychain)

0. Add a step to your workflow which installs the certificates and keychain profile. Here is an example:
   ```txt
   name: App build & sign
   on: push
   jobs:
     build_with_signing:
       runs-on: macos-latest
       steps:
         - name: Checkout repository
           uses: actions/checkout@v4

         - name: Install Apple certificates and notary profile
           env:
             BUILD_CERTIFICATE_BASE64: ${{ secrets.BUILD_CERTIFICATE_BASE64 }}
             INSTALLER_CERTIFICATE_BASE64: ${{ secrets.INSTALLER_CERTIFICATE_BASE64 }}
             P12_PASSWORD: ${{ secrets.P12_PASSWORD }}
             APPLE_ID: ${{ secrets.APPLE_ID }}
             APPLE_PASSWORD: ${{ secrets.APPLE_PASSWORD }}
             APPLE_TEAM: ${{ secrets.APPLE_TEAM }}
             KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
           run: |
             # create variables for file paths
             CERT_BUILD_PATH=$RUNNER_TEMP/build_certificate.p12
             CERT_INSTALLER_PATH=$RUNNER_TEMP/installer_certificate.p12
             KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
   
             # import certificates from secrets
             echo -n "$BUILD_CERTIFICATE_BASE64" | base64 --decode -o $CERT_BUILD_PATH
             echo -n "$INSTALLER_CERTIFICATE_BASE64" | base64 --decode -o $CERT_INSTALLER_PATH
   
             # create temporary keychain
             security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
             security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
             security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
   
             # import certificates to keychain
             security import $CERT_BUILD_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
             security import $CERT_INSTALLER_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
             security list-keychain -d user -s $KEYCHAIN_PATH
   
             # create notarytool profile
             xcrun notarytool store-credentials --apple-id "$APPLE_ID" --team-id "$APPLE_TEAM" --password "$APPLE_PASSWORD" velopack-profile

         - name: Compile your app
           ...

         - name: Create Velopack Release
           run: |
             dotnet tool install -g vpk
             vpk pack ... \
             --signAppIdentity "Developer ID Application: Your Name" \
             --signInstallIdentity "Developer ID Installer: Your Name" \
             --notaryProfile "velopack-profile" \
             --keychain $RUNNER_TEMP/app-signing.keychain-db

         # Or use dnx instead of installing globally:
         # - name: Create Velopack Release
         #   run: |
         #     dnx vpk --version 1.0.0 pack ... \
         #     --signAppIdentity "Developer ID Application: Your Name" \
         #     --signInstallIdentity "Developer ID Installer: Your Name" \
         #     --notaryProfile "velopack-profile" \
         #     --keychain $RUNNER_TEMP/app-signing.keychain-db
         # Replace 1.0.0 with your Velopack package version
         # Learn more: https://learn.microsoft.com/dotnet/core/tools/dotnet-tool-exec?WT.mc_id=DT-MVP-5003472

         - name: Clean up keychain
           if: ${{ always() }}
           run: security delete-keychain $RUNNER_TEMP/app-signing.keychain-db
   ```

#### Notarizing with an API key in CI
To use an [App Store Connect API key](#notarytool-api-key) instead of an Apple ID, replace the `APPLE_ID`, `APPLE_PASSWORD` and `APPLE_TEAM` secrets with these, and map them in the `env` of the install step:
   - `APPLE_API_KEY_BASE64` (b64 of your `.p8` file)
   - `APPLE_API_KEY_ID` (your Key ID)
   - `APPLE_API_ISSUER_ID` (your Issuer ID)

Then replace the `# create notarytool profile` command in that step with:
```sh
API_KEY_PATH=$RUNNER_TEMP/notary_api_key.p8
echo -n "$APPLE_API_KEY_BASE64" | base64 --decode -o $API_KEY_PATH
xcrun notarytool store-credentials --key $API_KEY_PATH --key-id "$APPLE_API_KEY_ID" --issuer "$APPLE_API_ISSUER_ID" --keychain $KEYCHAIN_PATH velopack-profile
rm $API_KEY_PATH
```

</TabItem>

<TabItem value="azure" label="Azure DevOps">
:::warning
The documentation here for Azure DevOps is provided by the community and is not verified by the Velopack team.
:::
1. Launch Keychain Access and open the "My Certificates" pane.

0. Select each certificate (one at a time), right click and select "Export". Save as a p12 file and make note of the password. You can use the same password for both certificates.
   :::tip
   If you can't see the export option, or exporting as a `.p12` is disabled, you may need to change which keychain or tab you are viewing. You should be on the "My Certificates" tab. 
   See https://stackoverflow.com/questions/15662377/unable-to-export-apple-production-push-ssl-certificate-in-p12-format for more information.
   :::

0. Copy the contents of the certificate to clipboard as base64, example:
   ```sh
   base64 -i CERT.p12 | pbcopy
   ```

0. Create 7 secrets in Azure Key Vault and expose them to Azure DevOps under the "Apple signing" variable group. Note that we use
   Key Vault instead of DevOps secrets because our certificates are too large (over 4K) to store in DevOps secrets.
   - `P12-PASSWORD` (password for the certificates)
   - `APPLE-ID` (your apple username)
   - `APPLE-PASSWORD` (your app-specific password from the notary step above)
   - `APPLE-TEAM` (your team id from the notary step above)
   - `KEYCHAIN-PASSWORD` (can be any random string, will be used to create a new keychain)
   - `BUILD-CERTIFICATE-BASE64` (base64 of your app cert)
   - `INSTALLER-CERTIFICATE-BASE64` (base64 of your installer cert)

0. Add steps to your pipeline to load the secrets, sign, and teardown:

    The YAML to set things up:
    ```
      variables:
      - group: Apple signing
      steps:
      - bash: |
          # create variables for file paths
          CERT_BUILD_PATH=$AGENT_TEMPDIRECTORY/build_certificate.p12
          CERT_INSTALLER_PATH=$AGENT_TEMPDIRECTORY/installer_certificate.p12
          KEYCHAIN_PATH=$AGENT_TEMPDIRECTORY/app-signing.keychain-db

          # import certificates from secrets
          echo -n "$BUILD_CERTIFICATE_BASE64" | base64 --decode -o $CERT_BUILD_PATH
          echo -n "$INSTALLER_CERTIFICATE_BASE64" | base64 --decode -o $CERT_INSTALLER_PATH

          # create temporary keychain
          security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH

          # import certificates to keychain
          security import $CERT_BUILD_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security import $CERT_INSTALLER_PATH -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
          security list-keychain -d user -s $KEYCHAIN_PATH

          # create notarytool profile
          xcrun notarytool store-credentials --apple-id "$APPLE_ID" --team-id "$APPLE_TEAM" --password "$APPLE_PASSWORD" --keychain $KEYCHAIN_PATH velopack-profile
        env:
          BUILD_CERTIFICATE_BASE64: $(BUILD-CERTIFICATE-BASE64)
          INSTALLER_CERTIFICATE_BASE64: $(INSTALLER-CERTIFICATE-BASE64)
          P12_PASSWORD: $(P12-PASSWORD)
          APPLE_ID: $(APPLE-ID)
          APPLE_PASSWORD: $(APPLE-PASSWORD)
          APPLE_TEAM: $(APPLE-TEAM)
          KEYCHAIN_PASSWORD: $(KEYCHAIN-PASSWORD)
        displayName: 🛠️ Install Apple certs and notary profile
    ```

    Tear it down:
    ```
      - bash: security delete-keychain $AGENT_TEMPDIRECTORY/app-signing.keychain-db
        displayName: 🧹 Clean up keychain
        condition: always()
    ``` 

    Sign on mac (assuming a powershell script):
    ```
    # Add signing parameters
    if ($IsMacOS) {
      $vpkCommand += @(
        '--signAppIdentity','Developer ID Application: Your Name',
        '--signInstallIdentity','Developer ID Installer: Your Name',
        '--notaryProfile','velopack-profile',
        '--keychain','$(Agent.TempDirectory)/app-signing.keychain-db'
      )
    }
    ```
</TabItem>

</Tabs>
