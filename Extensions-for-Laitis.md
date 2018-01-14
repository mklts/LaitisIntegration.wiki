#### Basic concepts
* Extensions communicate with Laitis via Named Pipes (<a href="https://msdn.microsoft.com/en-us/library/windows/desktop/aa365590(v=vs.85).aspx">more details</a>).
* Messages are sent in the contract format <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/ApiRequest.cs">`ApiRequest`</a>.
* Serialization is performed in JSON format.

&nbsp;

#### Laitis supports two types of extensions:

External extensions | Internal extensions
------------------- | -------------------
Can be written in almost any programming language | Should be written in C# for .Net Framework 4.5
Compiled into an executable, for example `.exe` | Compiled in `.dll`
Can be anywhere on the computer and consist of several files | They will be in the `AppData/Local/Laitis/Extensions` folder and should consist of one `.dll` file
Run manually by the user | Laitis launches them independently, each in a separate `Laitis.exe` process, as does `Chromium`
May have a private code | Must be open source on gitHub in this repository, in a separate folder with the name of the extension, sent by pull to the requester
Distributed independently by the creator | Laitis distributes them (will distribute) through the internal extension store
The creator of Laitis is not responsible for the extension and its performance | The creator of Laitis personally checks the extensions before approving them in the store for good faith and working capacity and bears reputational responsibility
Require efforts to connect/transfer contracts, serialization and integration | Requires minimal development effort
Example in the <a href="https://github.com/Mikolaytis/LaitisIntegration/tree/master/Laitis.ExternalExtensionExample"> Laitis.ExternalExtensionExample</a> project | Example in the <a href="https://github.com/Mikolaytis/LaitisIntegration/tree/master/Laitis.InternalExtensionExample"> Laitis.InternalExtensionExample</a> project.