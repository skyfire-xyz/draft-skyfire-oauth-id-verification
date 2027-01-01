---
title: "Identity Verification Methods Values"
#abbrev: ""
category: std

docname: draft-skyfire-oauth-id-verification-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
#number:
date:
consensus: true
v: 3
area: Security
workgroup: Web Authorization Protocol
keyword:
 - agent
 - identity
 - agentic
 - payment
 - commerce
venue:
  github: "skyfire-xyz/draft-skyfire-oauth-id-verification"
#  group: WG
#  type: Working Group
#  mail: WG@example.com
#  arch: https://example.com/WG
  latest: "https://skyfire-xyz.github.io/draft-skyfire-oauth-id-verification/draft-skyfire-oauth-id-verification.html"

author:
-
  name: Ankit Agarwal
  organization: Skyfire Systems Inc.
  email: ankit_agarwal@yahoo.com
  uri: https://skyfire.xyz
-
  ins: M. Jones
  name: Michael B. Jones
  organization: Self-Issued Consulting
  email: michael_b_jones@hotmail.com
  uri: https://self-issued.info/
-
  name: Nash Ali
  organization: Experian
  email: nash.ali@experian.com
-
  name: Srinivasa Thumma
  organization: Akamai
  email: sthumma@akamai.com

normative:
  RFC7519:

informative:
  RFC8126:
  ISO30107-1:
    target: https://www.iso.org/standard/83828.html
    title: "Information technology - Biometric presentation attack detection - Part 1: Framework"
    author:
      - org: International Organization for Standardization
    date: 2023
    seriesinfo:
      "ISO/IEC": "30107-1:2023"
  NIST.SP.800-63A-4:
    target: https://pages.nist.gov/800-63-4/sp800-63a.html
    title: "Digital Identity Guidelines: Identity Proofing and Enrollment"
    author:
      - org: National Institute of Standards and Technology
    date: 2025-08
    seriesinfo:
      "NIST Special Publication": "800-63A-4"
  RFC8485:
  FATF.Glossary:
    target: https://www.fatf-gafi.org/en/pages/fatf-glossary.html
    title: "FATF Glossary"
    author:
    - org: Financial Action Task Force
    date: false
  I-D.skyfire-oauth-kyapay-token:
  OpenID.Core:
    target: https://openid.net/specs/openid-connect-core-1_0.html
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    date: 2023-12-15
    author:
      - name: Nat Sakimura
      - name: John Bradley
      - name: Michael B. Jones
      - name: Breno de Medeiros
      - name: Chuck Mortimore
  IANA.JWT.Claims:
    author:
    - org: IANA
    target: https://www.iana.org/assignments/jwt
    title: JSON Web Token Claims
    date: false
  IANA.AMR:
    author:
    - org: IANA
    target: https://www.iana.org/assignments/authentication-method-reference-values
    title: Authentication Method Reference Values
    date: false
  OpenID.IDA:
    target: https://openid.net/specs/openid-ida-verified-claims-1_0.html
    title: "OpenID Identity Assurance Schema Definition 1.0 incorporating errata set 1"
    date: 1 July 2026
    author:
      - name: Torsten Lodderstedt
      - name: Daniel Fett
      - name: Mark Haine
      - name: Alberto Pulido
      - name: Kai Lehmann
      - name: Kosuke Koiwai

...

--- abstract

Knowing how a person's identity was verified can be important when making trust decisions.
This specification defines a claim and values for declaring how the person's identity was verified.


--- middle

# Introduction

Knowing how a person's identity was verified can be important when making trust decisions.
This specification defines the "ivm" (Identity Verification Methods) claim and values for it
for declaring how the person's identity was verified.
The "idv_time" (Identity Verification Time) claim conveys when that verification
result was established.
It also creates a registry for Identity Verification Methods Values
and initializes the registry with the values defined in this specification.

The usage of the "ivm" (Identity Verification Methods) claim parallels that of the
"amr" (Authentication Methods References) claim and uses parallel syntax.
Presence of a value in the claim indicates that the use of the indicated
identity verification method succeeded.

The "ivm" claim contains a set of identity verification methods that succeeded.
It does not provide evidence for or details of how they were used.
Should that level of detail be desired,
OpenID Identity Assurance Schema Definition 1.0 {{OpenID.IDA}} can be used,
either with the "ivm" claim, or separately.
Likewise, Vectors of Trust {{RFC8485}} can be used to provide more detail,
either with the "ivm" claim, or separately.

While this claim and values are general purpose
and can be used in any JSON Web Token (JWT) {{RFC7519}},
one use case for them is use in KYAPay tokens {{I-D.skyfire-oauth-kyapay-token}}.


# Conventions and Definitions

{::boilerplate bcp14-tagged}


# Identity Verification Methods {#ivm}

This section defines the "ivm" (Identity Verification Methods) claim and
values used with it to indicate that particular identity verification methods
were used.
In many ways, this parallels the "amr" (Authentication Methods References) claim
defined in {{OpenID.Core}}.
Like "amr", "ivm" is a JWT claim whose value is
an array that lists a set of methods that were used,
in this case, as identity verification methods,
rather than authentication method references.

## "ivm" (Identity Verification Methods) Claim {#ivmClaim}

The "ivm" (Identity Verification Methods) claim is a
JSON array of case-sensitive strings that are identifiers for
identity verification methods used.
For instance, values might indicate that both
physical document verification and database PII verification methods were used.
Values used in the "ivm" claim SHOULD be from those registered in the
IANA "Identity Verification Methods" registry
established by {{ivmRegistry}};
parties using this claim will need to agree upon the meanings of
any unregistered values used, which may be context specific.

## "idv_time" (Identity Verification Time) Claim {#idvTimeClaim}

The "idv_time" (Identity Verification Time) claim is OPTIONAL.
It is the time at which the identity verification result
described by the accompanying "ivm" claim was established.
Its value is a NumericDate {{RFC7519}},
as for the "auth_time" claim {{OpenID.Core}}.
This is the time when the issuer had completed all steps
required to assert that result.
It is not necessarily the earliest or latest individual evidence-collection event.
The times of individual verification steps are kept
in the verifier's record of the verification,
rather than inferred from "idv_time".

## Identity Verification Method Values {#ivmValues}

The following Identity Verification Method values
are defined by this specification.

### "dbv" (Database Verification of PII) Method {#dbvMethod}

{:vspace}
dbv:
: Database Verification of PII (match of name/address/dob/ssn/nid, etc.)
  using an unspecified number of consumer reporting data sources

### "dbv1" (Database Verification of PII One Source) Method {#dbv1Method}

{:vspace}
dbv1:
: Database Verification of PII (match of name/address/dob/ssn/nid, etc.)
  using one consumer reporting data source

### "dbvm" (Database Verification of PII Multiple Sources) Method {#dbvmMethod}

{:vspace}
dbvm:
: Database Verification of PII (match of name/address/dob/ssn/nid, etc.)
  using Multiple consumer reporting data sources

### "dig" (Digital ID Document Verification) Method {#digMethod}

{:vspace}
dig:
: Digital ID Document Verification (for example Mobile Driver's Licenses)

### "phy" (Physical ID Document Verification) Method {#phyMethod}

{:vspace}
phy:
: Physical ID Document Verification (for example via a real time capture of the front and back of DL or Passport photo page)

### "sec" (Secondary Document Verification) Method {#secMethod}

{:vspace}
sec:
: Secondary Document Verification (for example via bank statements, financial statements, utility bills, government-issued papers, etc.)

### "inp" (In-person Verification) Method {#inpMethod}

{:vspace}
inp:
: In-person Verification

### "vid" (Video Verification) Method {#vidMethod}

{:vspace}
vid:
: Video Verification (live video interview)

### "lfm" (Live Facial Match to Identity Evidence) Method {#lfmMethod}

{:vspace}
lfm:
: Live Facial Match to Identity Evidence (automated comparison of the person's
  face, captured live as an image or video, against the portrait on the identity
  evidence, such as the photo in an identity document, with presentation attack
  detection {{ISO30107-1}} applied to the live capture; see the Identity
  Verification Methods section of {{NIST.SP.800-63A-4}}).
  This value indicates that the person presenting was matched to the identity
  evidence. It is typically used together with a value for the verification
  of that evidence itself, such as "phy" or "dig".

### "brv" (Business Registry Verification) Method {#regMethod}

{:vspace}
brv:
: Business Registry Verification (match of the organization's legal name, registration number and status
  against an official company register, for example a US state's business registry, such as the Delaware
  Division of Corporations, or Companies House in the UK)

### "tin" (Tax Identification Number Verification) Method {#tinMethod}

{:vspace}
tin:
: Tax Identification Number Verification (match of the organization's legal name and tax identification number
  with the tax authority, for example via the US IRS TIN Matching program)

### "bdoc" (Business Document Verification) Method {#bdocMethod}

{:vspace}
bdoc:
: Business Document Verification (for example via a certificate of incorporation,
  a certificate of good standing, or a shareholder register)

### "bov" (Beneficial Owner Verification) Method {#bovMethod}

{:vspace}
bov:
: Beneficial Owner Verification (identification of the natural persons who ultimately own or control the
  organization, and verification of each one's identity; the term follows the definition of beneficial
  owner in {{FATF.Glossary}})

### "rep" (Representative Verification) Method {#repMethod}

{:vspace}
rep:
: Representative Verification (verification of the identity of the person acting for the organization,
  and of their authority to act for it)

## Example {#example}

The following is an example JWT Claims Set
for a person whose physical identity document was verified
and whose face, captured live, was matched to the portrait on that document:

~~~ json
{
  "iss": "https://server.example.com",
  "sub": "248289761001",
  "ivm": ["phy", "lfm"]
}
~~~

Without "lfm", the "ivm" claim would say only that the document was verified,
not that the person presenting it is the person it identifies.


# Security Considerations

The security considerations defined in
JSON Web Token (JWT) {{RFC7519}}
apply to this specification.


# Privacy Considerations

The privacy considerations defined in
JSON Web Token (JWT) {{RFC7519}}
apply to this specification.


# IANA Considerations

## JSON Web Token Claims Registration

This specification registers the following Claim in the
IANA "JSON Web Token Claims" {{IANA.JWT.Claims}}
established by {{RFC7519}}.

### "ivm" Claim

* Claim Name: ivm
* Claim Description: Identity Verification Methods
* Change Controller: Michael B. Jones - michael_b_jones@hotmail.com
* Reference: {{ivmClaim}} of this specification

### "idv_time" Claim

* Claim Name: idv_time
* Claim Description: Identity Verification Time
* Change Controller: Michael B. Jones - michael_b_jones@hotmail.com
* Reference: {{idvTimeClaim}} of this specification

## Identity Verification Methods Registry {#ivmRegistry}

This specification establishes the IANA "Identity Verification Methods" registry
for `ivm` claim array element values.
The registry records the Identity Verification Method value
and a reference to the specification that defines it.
This specification registers the Identity Verification Method values
defined in {{ivmValues}}.

Values are registered on an Expert Review
{{RFC8126}} basis after a three-week review period on the &lt;jwt-reg-review@ietf.org&gt; mailing
list, on the advice of one or more Designated Experts.
To increase potential interoperability, the Designated Experts are requested to encourage
registrants to provide the location of a publicly accessible specification
defining the values being registered,
so that their intended usage can be more easily  understood.

Registration requests sent to the mailing list for review should use
an appropriate subject
(e.g., "Request to register Identity Verification Method value: example").

Within the review period, the Designated Experts will either approve or
deny the registration request, communicating this decision to the review list and IANA.
Denials should include an explanation and, if applicable, suggestions as to how to make
the request successful.
Registration requests that are undetermined for
a period longer than 21 days can be brought to the IESG's attention
(using the <iesg@ietf.org> mailing list) for resolution.

IANA must only accept registry updates from the Designated Experts and should direct
all requests for registration to the review mailing list.

It is suggested that the same Designated Experts evaluate these
registration requests as those who evaluate registration requests
for the IANA "Authentication Method Reference Values" registry {{IANA.AMR}}.

Criteria that should be applied by the Designated Experts include
determining whether the proposed registration duplicates existing functionality;
whether it is likely to be of general applicability
or whether it is useful only for a single application;
whether the value is actually being used;
and whether the registration description is clear.

### Registration Template

{:vspace}
Identity Verification Method Name:
: The name requested (e.g., "dig") for the authentication method
  or family of closely related authentication methods.
  Because a core goal of this specification is for the resulting
  representations to be compact, it is RECOMMENDED that the name be short
  -- that is, not to exceed 8 characters without a compelling reason to do so.
  To facilitate interoperability, the name must use only
  printable ASCII characters excluding double quote ('"') and backslash ('\\')
  (the Unicode characters with code points U+0021, U+0023 through U+005B, and
  U+005D through U+007E).
  This name is case sensitive.
  Names may not match other registered names in a case-insensitive manner
  unless the Designated Experts state that there is a compelling reason
  to allow an exception.

{:vspace}
Identity Verification Method Description:
: Brief description of the Identity Verification Method
  (e.g., "Physical ID Document verification").

{:vspace}
Change Controller:
: For Standards Track RFCs, state "IETF". For others, give the name of the
  responsible party. Other details (e.g., postal address, email address, home page
  URI) may also be included.

{:vspace}
Specification Document(s):
: Reference to the document or documents that specify the parameter,
  preferably including URIs that
  can be used to retrieve copies of the documents.
  An indication of the relevant
  sections may also be included but is not required.


### Initial Registry Contents

#### "dbv" Method

* Identity Verification Method Name: dbv
* Identity Verification Method Description: Database Verification of PII
* Change Controller: IETF
* Specification Document(s): {{dbvMethod}} of this specification

#### "dbv1" Method

* Identity Verification Method Name: dbv1
* Identity Verification Method Description: Database Verification of PII One Source
* Change Controller: IETF
* Specification Document(s): {{dbv1Method}} of this specification

#### "dbvm" Method

* Identity Verification Method Name: dbvm
* Identity Verification Method Description: Database Verification of PII Multiple Sources
* Change Controller: IETF
* Specification Document(s): {{dbvmMethod}} of this specification

#### "dig" Method

* Identity Verification Method Name: dig
* Identity Verification Method Description: Digital ID Document Verification
* Change Controller: IETF
* Specification Document(s): {{digMethod}} of this specification

#### "phy" Method

* Identity Verification Method Name: phy
* Identity Verification Method Description: Physical ID Document Verification
* Change Controller: IETF
* Specification Document(s): {{phyMethod}} of this specification

#### "sec" Method

* Identity Verification Method Name: sec
* Identity Verification Method Description: Secondary Document Verification
* Change Controller: IETF
* Specification Document(s): {{secMethod}} of this specification

#### "inp" Method

* Identity Verification Method Reference Name: inp
* Identity Verification Method Reference Description: In-person Verification
* Change Controller: IETF
* Specification Document(s): {{inpMethod}} of this specification

#### "vid" Method

* Identity Verification Method Reference Name: vid
* Identity Verification Method Reference Description: Video Verification
* Change Controller: IETF
* Specification Document(s): {{vidMethod}} of this specification

#### "lfm" Method

* Identity Verification Method Name: lfm
* Identity Verification Method Description: Live Facial Match to Identity Evidence
* Change Controller: IETF
* Specification Document(s): {{lfmMethod}} of this specification

#### "brv" Method

* Identity Verification Method Name: brv
* Identity Verification Method Description: Business Registry Verification
* Change Controller: IETF
* Specification Document(s): {{regMethod}} of this specification

#### "tin" Method

* Identity Verification Method Name: tin
* Identity Verification Method Description: Tax Identification Number Verification
* Change Controller: IETF
* Specification Document(s): {{tinMethod}} of this specification

#### "bdoc" Method

* Identity Verification Method Name: bdoc
* Identity Verification Method Description: Business Document Verification
* Change Controller: IETF
* Specification Document(s): {{bdocMethod}} of this specification

#### "bov" Method

* Identity Verification Method Name: bov
* Identity Verification Method Description: Beneficial Owner Verification
* Change Controller: IETF
* Specification Document(s): {{bovMethod}} of this specification

#### "rep" Method

* Identity Verification Method Name: rep
* Identity Verification Method Description: Representative Verification
* Change Controller: IETF
* Specification Document(s): {{repMethod}} of this specification


--- back


# Acknowledgments
{: numbered="false"}

We would like to thank
Jean Diaconu
and
Rob Zagarella
for their contributions to the specification.


# Document History
{: numbered="false"}

[[ to be removed by the RFC Editor before publication as an RFC ]]

-05

* Updated RFC 5226 to RFC 8126.

-04

* Added the "lfm" (Live Facial Match to Identity Evidence) method and an example of its use.
* Added the "idv_time" (Identity Verification Time) claim.

-03

* Added the "brv", "tin", "bdoc", "bov", and "rep" methods for verifying organizations.

-02

* Described that the "ivm" claim contains a set of identity verification methods that succeeded.
* Described the relationship to the OpenID Identity Assurance claims.
* Added {:vspace} syntax to definition list entries.

-01

* Added "dbv1", "dbvm", "inp", and "vid" methods.
* Added Nash Ali and Srinivasa Thumma as authors.

-00

* Initial draft.
