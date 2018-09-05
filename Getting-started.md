## Registration
><i>A</i> [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) <i>that will provide access to Realm API.</i><br/>The process of obtaining [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) should be a one-time activity.

If you don't already have a devId and authKey, [<b>click here</b>](https://fs12.formsite.com/HiRez/form48/secure_index.html "Register to become developer") to become developer.

If your application is accepted, you will receive an e-mail from Hi-Rez Studios containing your personal [<b>``Credentials``</b>](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#credentials) within a few days.

***
## Credentials
><i>To access the API you'll need your own set of Credentials which consist of a Developer ID (devId) and an Authentication Key (authKey).</i>


Here are the Credentials for a sample account:

<table>
	<tr>
		<th> DevId </th>
		<th> AuthKey </th>
	</tr>
	<tr>
		<td> 1004 </td>
		<td> 23DF3C7E9BD14D84BF892AD206B6755C </td>
	</tr>
</table>

Use your personal Credentials to access the API via a <i>Representational State Transfer</i> (<b>REST</b>) Web Service hosted at [http://api.realmroyale.com](https://github.com/apugh/realm-api-proposal/wiki/Getting-Started#platform-endpoint-base-urls).

<i>**NOTE**</i>: The same devId and authKey combination should work for SmiteAPI, PaladinsAPI and RealmAPI, across all supported platforms. Do not request a new, If you already have a Credentials.
***

## Sessions

The Sessions are self-managed by the wrapper.