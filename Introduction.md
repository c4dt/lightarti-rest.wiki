<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.824 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β33
* Thu May 05 2022 03:00:47 GMT-0700 (PDT)
* Source doc: 2022-03-18 - Lightarti
* Tables are currently converted to HTML tables.

WARNING:
You have 4 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 0.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p>
<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Address to whom?



* Partners engineers
* Involve decision makers


## Next steps



* Linus regarde pour use-case avec la Factory
    * Governments and companies that want to collect data in a privacy-preserving way - SwissCovid, CFF, ICRC
    * Federated learning where data needs to be hidden ([cliqz](cliqz.com)?)
    * Sending mails in a privacy-preserving way (Protonmail)
    * Privacy preserving chat applications ([Cwtch](https://cwtch.im/))
    * Fast track to meet up police in Beijing
* Faire une interview avec la Factory
* Publier sur les réseaux


## Done



* Linus refait le document à la David:
    * My suggestion to facilitate comprehension:
    * 1) Problem statement (what are we trying to solve) -> more mobile app privacy through a tor-based tech.
    * 2) Challenges -> discussion on existing solutions, such as VPN vs Tor.
    * - Tor not appropriate for mobile app
    * - bandwidth challenges
    * 3) C4DTs contribution -> mobile library called lightarti-rest with following features:
    * - Easy integration in native Android- and iOS apps
    * - Use a fixed list of nodes that is only updated once a week
    * 4) Where can I get it?
    * 
    * A) Appendix:
    * Comparison to other mobile libraries


# 


# Anonymous Communication in Mobile Apps

Since the beginning of the commercial internet, and even more so with the start of mobile apps, there is a tendency to collect as much data from the users as possible. This data is used to monetize the users by selling it to other companies [1]. But it can also be used by governments to track users, even when the government said they will not do it [2].

Fortunately, over the last couple of years, there has been an outcry over all this data usage, which is often opaque to the end user. So a lot of apps, specifically government-funded apps, are looking for a way to gather data in a privacy-preserving, anonymous way.

An example of this is the SwissCovid app, which showed that it is possible to keep the anonymity of the users, while still offering a service. But even in SwissCovid, the ISPs could see that the app is connecting to the central server. And the central server needed to take extra steps to make sure it didn’t log the IP addresses of the users. This made it impossible to collect statistics about the app usage.

There are two main technologies that can help to anonymize the users network traffic: VPNs and Tor.


## Difference Between VPN and Tor

A Virtual Private Network (VPN) creates a protected connection between two computers on the internet. This protects the user against a curious ISP, but the VPN servers will still know which user communicates with which server. 

The Tor network, on the other hand, hides the user traffic from both the ISP and the destination server by sending all packets from the user through a series of randomly selected nodes. It is set up in such a way that no single node has a complete overview of the traffic. Only a global observer can try to deanonymize the traffic, and only with a very high cost [5].

While using Tor on a desktop computer is quite easy, using it on mobile devices is difficult for at least two reasons:



1. Finding a library that is suitable for inclusion in a mobile app
2. Handling the additional bandwidth requirement for using tor


### Finding a Suitable Library

The solutions to include Tor in a mobile app presented in the Annex A all have different shortcomings: 



* The need to install an additional app for the user (Orbot)
* Not available for both Android and iOS
* Difficult to set up and integrate (original Tor client)
* Outdated libraries


### Bandwidth Requirements for Tor

Using the Tor network has a very high overhead because the client needs to download a list of all available nodes. This list weighs more than 10MB and needs to be updated a couple of times per day. So for clients relying on a small mobile data plan, and an app that is used on a daily basis, this solution will use 500MB or more per month, which might exceed the bandwidth budget of the client.

ADD HERE: This is not as secure as the original Tor.


## Lightarti-rest

There is a new Tor-library called arti [3], which is written in Rust and is being actively developed, supported by a grant from the ZCash foundation [4]. We built a wrapper around this library that can be included directly in mobile apps for Android and iOS. It solves the two problems above in the following way:



1. The library is available natively for both Android and iOS
2. It reduces the required bandwidth by using a set of nodes that is only updated once a week

Our wrapper over arti led us to collaborate with the authors of arti to make sure that our libraries can use unmodified code [6]. This is important for maintaining the project over a longer timespan.


### Native Library

Our library is based on arti, which is not a complete replacement for Tor yet, as of April 2022. But it is stable enough to be used as a client. Using this library we created a wrapper that offers a simple REST interface for your application.

The library is available for both Android as a java package, and for iOS as a Swift package. We also offer small test-applications that show how to use the library. This includes the code to download the node-list and initiate a request.

Through our work with the original arti team, we make sure that our code can follow the code of the project and is easily maintainable.


### Bandwidth Reduction

To reduce the bandwidth requirement, we use an _honest but curious_ attacker model: the server is thought to be honest, but will look at all the traffic. We suppose this is either a democratic government that wants to protect its citizens, or a company with strong commitment to privacy.

Using this attacker model, our library creates a list of the fastest and most reliable nodes, and offers it for download to the mobile clients. Once per week the mobile clients can download this packet, which only has the size of about 100kB. To improve reliability, the client can download a file that is created daily and which indicates nodes that don’t work anymore.

An example of this list is available on github, and updated daily. But the scripts are available to create your own list on your own servers.


## Where to get it

The libraries themselves are available here:



* Android: [https://github.com/c4dt/lightarti-rest-android](https://github.com/c4dt/lightarti-rest-android) 
* iOS: [https://github.com/c4dt/lightarti-rest-ios](https://github.com/c4dt/lightarti-rest-ios) 

We made two very simple applications to show how to use the library. For Android, the test app is in the same repo as the library itself. For iOS, it is here: [https://github.com/c4dt/lightarti-rest-ios-test](https://github.com/c4dt/lightarti-rest-ios-test) 

The repository for creating the node list has a github-workflow which automatically creates a new list of nodes every week, and a list of inactive nodes every day:

[https://github.com/c4dt/lightarti-directory](https://github.com/c4dt/lightarti-directory) 


## Contact

If you have questions, requests, or ideas how to improve this further, don’t hesitate to open a github-issue in one of the projects, or contact us at [c4dt-dev@listes.epfl.ch](mailto:c4dt-dev@listes.epfl.ch) 


# Links



* [1] - Companies buying and selling user data
* [2] - [Luca app data used by police](https://www.swr.de/swraktuell/rheinland-pfalz/mainz/polizei-ermittelt-ohne-rechtsgrundlage-mit-daten-aus-luca-app-100.html)
* [3] - [https://gitlab.torproject.org/tpo/core/arti](https://gitlab.torproject.org/tpo/core/arti) 
* [4] - [ZOMG Grant for Arti](https://grants.zfnd.org/proposals/215972995-arti-a-pure-rust-tor-implementation-for-zcash-and-beyond)
* [5] - [NSA presentation: “Tor stinks”](https://www.theguardian.com/world/interactive/2013/oct/04/tor-stinks-nsa-presentation-document)
* [6] - [PR in Arti](https://gitlab.torproject.org/tpo/core/arti/-/merge_requests/318) - [Issue](https://gitlab.torproject.org/tpo/core/arti/-/merge_requests/318) - [Issue](https://gitlab.torproject.org/tpo/core/arti/-/issues/268)


## Appendix A - Other Tor Libraries for Mobile Applications


<table>
  <tr>
   <td>App
   </td>
   <td>Description
   </td>
   <td>Android
   </td>
   <td>iOS
   </td>
   <td>Last Update
   </td>
  </tr>
  <tr>
   <td><a href="https://guardianproject.info/apps/org.torproject.android/">Orbot</a>
   </td>
   <td>Mobile app that offers a proxy for other apps
   </td>
   <td><a href="https://github.com/guardianproject/orbot">Yes</a>
   </td>
   <td><a href="https://github.com/guardianproject/orbot-ios">Yes</a>
   </td>
   <td>2022/04
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/iCepa/Tor.framework/tree/pure_pod">Tor.framework</a>
   </td>
   <td>Library depending on the original Tor source
   </td>
   <td>No
   </td>
   <td><a href="https://github.com/iCepa/Tor.framework/tree/pure_pod">Yes</a>
   </td>
   <td>2022/03
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/guardianproject/tor-android">Tor-android</a>
   </td>
   <td>Library depending on the original Tor source
   </td>
   <td><a href="https://github.com/guardianproject/tor-android">Yes</a>
   </td>
   <td>No
   </td>
   <td>2022/03
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/thaliproject/Tor_Onion_Proxy_Library">Tor_Onion_Proxy_Library</a>
   </td>
   <td>Library that creates a Tor proxy directly in your app
   </td>
   <td><a href="https://github.com/thaliproject/Tor_Onion_Proxy_Library">Yes</a>
   </td>
   <td>No
   </td>
   <td>2021/01
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/c4dt/lightarti-rest">Lightarti</a>
   </td>
   <td>Library using arti to connect to the Tor network with bandwidth reduction
   </td>
   <td><a href="https://github.com/c4dt/lightarti-rest-android">Yes</a>
   </td>
   <td><a href="https://github.com/c4dt/lightarti-rest-ios">Yes</a>
   </td>
   <td>2022/04
   </td>
  </tr>
</table>

