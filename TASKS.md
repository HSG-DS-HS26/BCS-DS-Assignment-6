# Assignment 6: Distributed Knowledge Graphs

Course: Distributed Systems

**Deadline: December 23, 2026, at 23:59 CET.**

**IMPORTANT**: This is a one-week assignment. However, you have nearly two weeks to complete it.

One group member should create a private repository from the template and grant the other member **Write** access. Enter both students' details in the table below.

| Student name | GitHub handle |
| --- | --- |
| `TODO` | `TODO` |
| `TODO` | `TODO` |

> In this exercise, you will gain hands-on experience with distributed knowledge graphs and [`Solid`](https://solidproject.org/about).
>
> Solid is a project that uses Linked Data to re-decentralize the Web by decoupling applications from data. In Solid, users store their data in personal data stores (known as pods) — and then explicitly grant the applications they use access to their data.

**The assignment repository:**
**<https://github.com/HSG-DS-HS26/BCS-DS-Assignment-6>**

One group member should click **Use this template** to create the group's private repository. Do not fork or directly clone the template repository. Using the template allows you to create a private repository rather than a public one.

| Task | Description | Points |
|---|---|---:|
| 1 | Your Personal Solid Pod | 1 |
| 2 | Query the Distributed Social Graph | 1 |
| 3 | A Solid-Based Application | 1 |
| 4 | Reflection Questions | 1 |
| 6 | Recorded Presentation | 2 |
| | **Total** | **6** |

---

## ★ Task 1: Your Personal Solid Pod (1 pt)

First, each group member needs to create their own Solid pod. For this assignment, you will use our research group's instance of the Solid Community Server. You can register using an email address and a password at https://wiser-solid-xi.interactions.ics.unisg.ch/.account/login/password/register/. Give your pod a name associated with your identity, and remember your credentials — you will not receive an email confirmation after creating your pod. Then, you will see the following information:

1. The URL of your new pod, e.g., https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/.

2. Your WebID (e.g., https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/profile/card#me), a unique identifier assigned to you and used to authenticate with Solid applications. Dereferencing the WebID retrieves your WebID profile document. The document describes your WebID's subject using the [`Friend-of-a-Friend (FOAF) ontology`](https://xmlns.com/foaf/spec/).

Next, both members of your group should create a new Turtle document in their Solid pod and describe the group and its members, identified by their WebIDs, using the FOAF ontology. Use a pod editor such as [`Penny`](https://jeremylemee.github.io/penny/). **Note:** The linked version is a fork of the original Penny application.

**Warning:** If you introduce syntax errors that make your profile an invalid Turtle document, you may lose access to your pod. You can use a Turtle validator (e.g., https://felixlohmeier.github.io/turtle-web-editor/) to edit your profile and ensure that it conforms to the Turtle syntax. You should also ensure that the triple with the property `solid:oidcIssuer` remains present. The recommended fork of Penny checks the validity of your profile. If you lose access to your pod, contact [`Jérémy`](mailto:jeremy.lemee@unisg.ch). Keep a backup of your latest valid profile so that you can provide it if necessary.

To make the group profile publicly readable:

1. Use the Penny application to create the [`access control list (ACL)`](https://solid.github.io/web-access-control-spec/) for the group profile. The default ACL grants the owner read and write access to the profile but grants no access to other users. Ensure that you retain write access so that you can modify the document later.

2. In the ACL for the group profile, add a new Thing using **New Thing**, then use **Convert to Access Control.** to convert it into an access control rule. Grant everyone read access, but not write access.

Then, each group member should edit their FOAF profile to add triples specifying (1) their name, (2) their email address, (3) the URL of their group profile, and (4) at least two friends or acquaintances in the Distributed Systems course (including members of other groups). See the following example of a FOAF profile document: https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/profile/card#me. Finally, use a Linked Data browser, such as one of the following browser extensions for [`Chrome`](https://chromewebstore.google.com/detail/openlink-structured-data/egdaiaihbdoiibopledjahjaihbmjhdj) or [`Firefox`](https://addons.mozilla.org/en-US/firefox/addon/rdf-browser/), to navigate the distributed social graph. You should include each group member's profile and the group profile in your submission as Turtle files.

### To Do

- [ ] Create a Solid pod for each group member.
- [ ] Complete each WebID profile with the required information.
- [ ] Create and populate the group profile.
- [ ] Create the ACL for the group profile and use it to make the group profile publicly readable.
- [ ] Include all individual profiles and the group profile as Turtle files in your submission.
- [ ] Complete the [`Report`](Report.md) with the required information.

### Grading

Each group member has created a pod and completed their profile. The group profile has been created and is publicly readable. All required profiles are included in the submission as Turtle files Task 1 in the [`Report`](Report.md) is completed.

---

## ★ Task 2: Query the Distributed Social Graph (1 pt)

Now that you have created a distributed knowledge graph, you can use SPARQL to query this
graph. For instance, the following SPARQL query retrieves Jérémy’s full name from his
FOAF profile:

```sparql
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT DISTINCT ?name
WHERE {
    <https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/profile/card#me>
        foaf:name ?name .
}
```

This example query associates the `foaf:` prefix with a namespace IRI.
The prefixed name `foaf:name` is therefore equivalent to the full IRI `<http://xmlns.com/foaf/0.1/name>`. To run SPARQL queries
against RDF resources stored in Solid pods, we will use the [`Comunica`](https://comunica.dev/) knowledge graph querying framework. You will need to install the following command-line tools:

1. [`Comunica SPARQL`](https://www.npmjs.com/package/@comunica/query-sparql), for querying RDF sources (e.g., RDF documents and SPARQL endpoints). See also the [Comunica command-line documentation](https://comunica.dev/docs/query/getting_started/query_cli/).

2. [`Comunica SPARQL Link Traversal`](https://www.npmjs.com/package/@comunica/query-sparql-link-traversal), for querying Linked Data on the Web.

If npm is not already installed, install it first. Instructions on how to do this are available [`here`](https://nodejs.org/en/download/package-manager).

Install Comunica using the following command:

```bash
npm install -g @comunica/query-sparql@5.5.1
```

Install Comunica SPARQL Link Traversal using the following command (you need to use version 0.7.0):

```bash
npm install -g @comunica/query-sparql-link-traversal@0.7.0
```

Your task is to use your WebID as an entry point to discover other people in the
distributed social graph. Use Comunica to create and execute the following queries from the
command line and record the results in `Report.md`:

1. Create a SPARQL query to retrieve the IRI of your group from your FOAF profile. Save the query in [`query_group.rq`](query_group.rq). Use `comunica-sparql` to execute the query against your WebID profile using the following command:

   ```bash
   comunica-sparql "<WEBID>" -f query_group.rq
   ```

   Replace `<WEBID>` with your actual WebID before running the command.

2. Retrieve the names of all people in your distributed social graph (i.e., people you know
   directly or indirectly) using your profile as an entry point. To do this, you will need to
   write a navigational query (see the lecture slides) in [`query_friends.rq`](query_friends.rq)and use link traversal (using the `comunica-sparql-link-traversal` command):
   
    ```bash
   comunica-sparql-link-traversal "<WEBID>" -f query_friends.rq --lenient -l debug
   ```
   
   Execute the same query without link traversal and compare the results. Save the query in [`query_friends.rq`](query_friends.rq) and explain the results in [`Report.md`](Report.md).

    ```bash
   comunica-sparql "<WEBID>" -f query_friends.rq -l debug
   ```

**Note:** By setting the logging level to debug (add the `-l debug` option to each command), you can observe the HTTP requests sent during query execution.

### To Do

- [ ] Write and execute`query_group.rq`.
- [ ] Write `query_friends.rq`.
- [ ] Execute the second query with and without link traversal.
- [ ] Explain the results in `Report.md`.

### Grading

The SPARQL queries are syntactically valid and retrieve the requested information. The results are explained in [`Report.md`](Report.md).

---

## ★ Task 3: A Solid-Based Application (1 pt)

Use the [`MediaKraken`](https://noeldemartin.github.io/media-kraken/) application to create a collection of movies. The collection will be stored in your Solid pod, with information about each movie stored in a separate file in a private `movies/` container in your pod.

First, complete the following configuration steps:

1. Ensure that your pod does not contain a `movies/` container. This container will be created by MediaKraken. **Warning:** Back up any existing data you wish to retain before deleting containers. If such a container already exists, delete it. Also check for other containers whose names contain `movies`. Limit deletion to containers relevant to the MediaKraken configuration.
2. Create a container named `settings/` in your pod (the trailing slash is required to create a container).
3. In the `settings/` container, create an empty file named `privateTypeIndex`.
4. Add a link to the `privateTypeIndex` file in your WebID profile.

   ```turtle
   <#me> solid:privateTypeIndex <path_to_privateTypeIndex> .
   ```

5. Add a reference to your pod's URL in your WebID profile:

   - Add the following prefix declaration:

     ```turtle
     @prefix pim: <http://www.w3.org/ns/pim/space#> .
     ```

   - Then, add the following triple to your profile:

     ```turtle
     <#me> pim:storage <path_to_pod_url> .
     ```

Replace `<path_to_privateTypeIndex>` and `<path_to_pod_url>` in the Turtle examples with the corresponding resource IRIs enclosed in angle brackets.

See my [`WebID profile`](https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/profile/card#me) for an example of how to configure the profile.

Then, you can sign in to [`MediaKraken`](https://noeldemartin.github.io/media-kraken/) using your WebID and Solid credentials. If you encounter any issues when signing in to [`MediaKraken`](https://noeldemartin.github.io/media-kraken/), verify that the preceding configuration steps have been completed correctly. Each group member should then add movies to their own Solid pod. After that, the movie metadata is stored in individual files in the `movies/` container in the pod. However, the container is not publicly readable. To make it publicly readable:

1. Use the Penny application to create the access control list (ACL) for the `movies/` container. The default ACL grants the owner read and write access to the container and the resources it contains but grants no access to other users.

2. In the ACL for the `movies/` container, add a new Thing using **New Thing**, then use **Convert to Access Control.** to configure it as an access control rule. Grant everyone read access to the container and its resources, but not write access.

See <https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/movies/> for an example of such a container. The contents of the container should be visible even to unauthenticated users.

Then, you need to add a link to the `movies/` container in your profile. Add the following triple:

```turtle
<#me> <https://example.org/hasMovieContainer> <path_to_movies_container> .
```

Replace `<path_to_movies_container>` with the actual movie container IRI enclosed in angle brackets.

See my [`profile`](https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/profile/card#me) for an example.

Your task is then to update the provided JavaScript project template (the [`app.js`](Task3/app.js) file in the `Task3/` directory) that uses the [Comunica framework](https://comunica.dev/docs/query/getting_started/query_app/) to retrieve the titles and images of all movies added to your pod using MediaKraken. To do so, you will have to provide the URL of your pod's `movies/` container as input and complete the SPARQL queries required by the project template.

Finally, we ask you to implement an additional feature to retrieve the movies stored in the pods of all group members. The application itself should then be able to retrieve all the movies from the pods of the group members when given the URL of the group profile as input. **Note**: Use `ex:hasMovieContainer` get the movies/ container from a WebId profile. 

### Instructions

The application supports two operations:

1. Displaying the titles and images of all movies contained in one movie container. In the application, you provide the URL of the movie container and click the **Submit** button. You can complete this feature by implementing the SPARQL queries in the `handle_query` function in [`app.js`](Task3/app.js).

2. Displaying the titles and images of all movies stored in the group members' movie containers. In the application, you provide the URL of the group profile (e.g., https://wiser-solid-xi.interactions.ics.unisg.ch/jlemee/bcs-ds-2025-ta-group) and click the **Submit Group** button. You can complete this feature by implementing the SPARQL queries in the `handle_query_group` function in [`app.js`](Task3/app.js).

**Note:** You can also modify [`index.html`](Task3/index.html) but this is not required.

Run `npm install` from the `Task3/` directory to install the project's dependencies.

Then, run `npm start` to start the application. Open `http://localhost:5000` in your browser to access the application.

**Note:** We recommend testing your application in Google Chrome to ensure more consistent rendering of the movie collection. You can also use a different port if port 5000 is already in use on your machine.

### To Do

Each group member completes the first three items for their own pod. The group implements the JavaScript application collectively.

- [ ] Add movies to your pod using MediaKraken.
- [ ] Make the `movies/` container publicly readable.
- [ ] Complete your profile with the required information.
- [ ] Complete the provided template with SPARQL queries.
- [ ] Extend the application to retrieve movies for all members of the group.

### Grading

Each group member's pod contains a publicly readable movie collection, and each WebID profile links to its corresponding movie container. The application correctly retrieves and displays the movie titles and images from both an individual movie container and the movie containers of all group members.

---

## ★ Task 4: Reflection Questions (1 pt)

Answer the following theoretical questions in [`Report.md`](Report.md):

1. (0.5 pt) One of your colleagues claims that a Solid pod is itself represented as a knowledge graph. Do you agree with this statement? Justify your answer briefly.

2. (0.5 pt) One of the core principles of Solid is to decouple applications from data. Explain in your own words what this means and discuss its technical and societal implications.

### To Do

- [ ] Answer the questions in [`Report.md`](Report.md).

### Grading

All questions in [`Report.md`](Report.md) have been answered correctly, and the answers are adequately justified.

---

## ★ Task 5: Recorded Presentation (2 pts)

The blog post [`Why RDF Is the Natural Knowledge Layer for AI Systems`](https://bryon.io/why-rdf-is-the-natural-knowledge-layer-for-ai-systems-a5fd0b43d4c5) presents arguments for using RDF to provide AI systems with context from independently managed knowledge sources. Explain one argument made in the blog post that relates the provision of data for AI systems to the [`Linked Data principles`](https://www.w3.org/DesignIssues/LinkedData). Explain this argument in your own words, illustrate it with a concrete example, and critically discuss one limitation or challenge associated with it.

The video should be at most 3 minutes.

### To Do

- [ ] Read the blog post [`Why RDF Is the Natural Knowledge Layer for AI Systems`](https://bryon.io/why-rdf-is-the-natural-knowledge-layer-for-ai-systems-a5fd0b43d4c5).
- [ ] Explain one argument presented in the blog post and relate it to the [`Linked Data principles`](https://www.w3.org/DesignIssues/LinkedData). Illustrate it with one concrete example.
- [ ] Discuss the benefits and at least one limitation or challenge associated with this argument.
- [ ] Prepare your slides and save them as `slides.pdf`.
- [ ] Record your presentation and save it as `presentation.mp4`.
- [ ] Commit and push both files to your GitHub repository **or** include them in your Canvas submission.

### Grading

The slides and recording are included in the submission. They clearly explain the selected argument and its relationship to the Linked Data principles. They illustrate it with a concrete example, and present a well-reasoned assessment of its benefits and limitations or challenges of the Linked Data principles.

---

## Use of AI Agents

You may use AI agents to assist with the implementation of the JavaScript application in Task 3.

However, you may not use AI for writing the SPARQL queries or answering the reflection questions.
