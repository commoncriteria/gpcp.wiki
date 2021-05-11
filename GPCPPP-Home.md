
**Relevant CSfC Requirements**

* EUD with DAR 
*    - Continuous physical control required
* Classified EUD 
*  - Rely on the environment for physical protection
*  - Continuous physical control required
*  - DAR required to store keys
* Thin EUD
*  - DAR required to store keys
*  - Continuous physical control required

* MA-EU-10  An EUD must be de-authorized from the network and submitted for Forensic Analysis if suspected of being compromised.
* MA-EU-11 An EUD must be destroyed if it has been determined to be compromised through Forensic Analysis.
* MA-EU-41 The EUD must perform a wipe of all protected data after 10 or less authentication failures. 
* MA-EU-57 USB debugging capabilities must be disabled on the EUDs.
* MA-CM-3 All solution components must be configured with a monitoring service that detects all
				changes to configuration. All O Optional
* MA-AU-9 Solution components must log all actions performed on the audit log (i.e., off-loading, deletion, etc.).		
* MA-GD-7 Users must periodically inspect the physical attributes of EUDs for signs of tampering or
				other unauthorized changes.		
* MA-GD-30 All hardware components must be tracked through an AO-approved inventory
				management process that identifies each component as part of a CSfC Solution. All T=O
* MA-GD-31 Users must maintain continuous physical control of the EUD as defined by local policy.
* MA-RP-11 Solution owners must report any evidence of malicious physical tampering with solution components.

- Assured erase as a service to tenant.
- Disabling debug interfaces
- Log requirements, dropping, preserving,
- User roles, Admin
- Admin login
- TEE requirement. A lame one that should be replaced by a module or something someday. 
- Management functions?
- Roles: Administrator and client software, and regular users? Are regular users any different than client software?
  Maybe. But in their role as people, how are they different than administrators?
- We have no user interface requirements? Should we have any? Probably too generic.
- FIA_AFL_EXT.1 Authorization Failure Handling
- FIA_UAU.2 User Authentication before Any Action
- FIA_UAU.5 Multiple Authentication Mechanisms
- FMT_MOF_EXT.1 Management of Security Functions Behavior
- FMT_SMF.1 Specification of Management Functions
- FMT_SMR.2 Restrictions on Security Roles
-  


**Core Functionality**
* X FPT_ROT_EXT.1 Platform Integrity Root
* X FPT_ROT_EXT.2 Platform Integrity Extension
* X FPT_PPF_EXT.1 Protection of Platform Firmware and Critical Data
* X FPT_RVR_EXT.1 Platform Firmware Recovery
* X FPT_TUD_EXT.1 Trusted Update of Platform Firmware
* X FPT_TUD_EXT.2 Platform Firmware Authenticated Update Mechanism
* X FPT_TUD_EXT.3 Platform Firmware Delayed-Authentication Update Mechanism
* X FPT_TUD_EXT.4 Secure Local Platform Firmware Update Mechanism

**Extended Core**
* O FPT_PHP.1 Passive detection of physical attack
* O FPT_PHP.2 Notification of physical attack
* O FPT_PHP.3 Resistance to physical attack
* O FPT_PHP_EXT.1 Hardware Component Integrity Protection (Supply Chain/Replacement Part Validation (NIST SP 1800-34 "Validating the Integrity of Servers and Client Devices" (in progress))

**Tenant Services**
* O FCS_ENT_EXT.1 Entropy for Tenant Software
* O FDP_TEE_EXT.1 Trusted execution environment for tenant software
* O Anti-exploitation mitigations for tenant software (execution environment mitigations) (buffer overflow protections, etc.) (look at OS and App for these).

**Platform-provided cryptographic services (supported by DSC)**
* O Asymmetric-Key Generation [FCS_CKM.1/AK]
* O Symmetric-Key Generation [FCS_CKM.1/SK]
* O Private-Key Cryptography (FCS_CKM.2 - Key Establishment)
* O Public-Key Cryptography (FCS_CKM.2 - Key Establishment)
*   Symmetric-Key Cryptography (FCS_COP.1/SKC, [FTP_CCMP_EXT.1,FTP_GCMP_EXT.1])
* O KEK Creation (FCS_CKM.1/KEK - KEK Generation)
* O Random-Bit Generation (FCS_RBG_EXT.1, [FCS_ENT_EXT.1])
* O RNG Seeding FCS_RBG_EXT.1, [FCS_RBG_EXT.2]
* O Key Wrapping (FCS_COP.1/KeyEnc)
* O Cryptographic Hashing (FCS_COP.1/Hash) **
* O Cryptographic Keyed Hash (FCS_COP.1/HMAC)
*   Password Hashing (PBKDF) [FCS_COP.1/PBKDF]
*   Signature Generation (FCS_COP.1/SigGen)
* O Signature Verification (FCS_COP.1/SigVer) **
*   Factory Reset FDP_FRS_EXT.1, [FDP_FRS_EXT.2]
*   Destroy Persistent Secrets (FCS_CKM.4)
*   Set Root Encryption Key (mutable H/W) (FCS_STG_EXT.1)
*   Store Persistent Secrets (FCS_STG_EXT.1-3)
*   Wrap Transient Secrets (FCS_STG_EXT.1-3)
*   Get Time Stamp (FPT_STM.1)
*   Cryptographic Self-Tests (FPT_TST.1)

Extras from DSC

* o FCS_CKM_EXT.5 Cryptographic Key Derivation
--

### Physical Protections

For some use cases, physical security assumed to be commensurate with the value of the information is provided by the operational environment.

FPT_PHP.1 Passive detection of physical attack, provides for features that
indicate when a TSF device or TSF element is subject to tampering.
However, notification of tampering is not automatic; an authorized user must
invoke a security administrative function or perform manual inspection to
determining if tampering has occurred.

FPT_PHP.2 Notification of physical attack, provides for automatic
notification of tampering for an identified subset of physical penetrations.

FPT_PHP.3 Resistance to physical attack, provides for features that prevent
or resist physical tampering with TSF devices and TSF elements.


## FPT_PHP.1 Passive detection of physical attack (use case)

* FPT_PHP.1.1 The TSF shall provide unambiguous detection of physical tampering that might compromise the TSF.

* FPT_PHP.1.2 The TSF shall provide the capability to determine whether physical tampering with the TSF's devices or TSF's elements has occurred. 

TSS
The evaluator shall examine the TSS to ensure it describes the methods used by the TOE to detect physical tampering.
Guidance
There are no AGD evaluation activities for this component.
KMD
There are no KMD evaluation activities for this component.
Tests
??


## FPT_PHP.2 Notification of physical attack (use case)

* FPT_PHP.2.1 The TSF shall provide unambiguous detection of physical tampering that might compromise the TSF.

* FPT_PHP.2.2 The TSF shall provide the capability to determine whether physical
tampering with the TSF's devices or TSF's elements has occurred.

* FPT_PHP.2.3 For [assignment: list of TSF devices/elements for which active detection is
required], the TSF shall monitor the devices and elements and notify
[assignment: a designated user or role] when physical tampering with the
TSF's devices or TSF's elements has occurred.

TSS
The evaluator shall examine the TSS to ensure it describes the methods used by the TOE to detect physical tampering and how the TOE will respond when physical tampering has been detected.
Guidance
There are no AGD evaluation activities for this component.
KMD
There are no KMD evaluation activities for this component.
Tests
??



## FPT_PHP.3 Resistance to physical attack (use case)

* FPT_PHP.3.1 The TSF shall resist [assignment: physical tampering scenarios] to the
[assignment: list of TSF devices/elements] by responding automatically
such that the SFRs are always enforced.

TSS
The evaluator shall examine the TSS to ensure it describes the methods used by the TOE to detect physical tampering and how the TOE will respond/resist when physical tampering has been detected.
Guidance
There are no AGD evaluation activities for this component.
KMD
There are no KMD evaluation activities for this component.
Tests
??


### Hardware Component Integrity

"The scope of the project is limited to manufacturing and OEM processes that protect against counterfeits, tampering, and insertion of unexpected software and hardware, and the corresponding customer processes that verify that client and server computing devices and components have not been tampered with or otherwise modified. Manufacturing processes that cannot be verified by the customer are explicitly out of scope."
https://www.nccoe.nist.gov/sites/default/files/library/project-descriptions/tpm-sca-project-description-final.pdf

## FPT_PHP_EXT.1 Hardware Component Integrity (optional/use case?)

### FPT_PHP_EXT.1.1

The integrity of all platform hardware components outside of the platform integrity root specified in FPT_ROT_EXT.1 shall be verified 
prior to execution or use through [assignment: method for ensuring integrity of platform hardware components].

### FPT_PHP_EXT.1.2

The TOE shall take the following actions if an integrity check specified in FPT_PHP_EXT.1.1 fails:

* Halt
* Notify an administrator/user by [selection: generating an audit event, [assignment: other notification method]], and

[selection:

* Stop all execution and shut down
* Continue execution without the integrity-compromised component

] [selection:

* automatically
* in accordance with administrator-configurable policy
* by express determination of an administrator/user

].

TSS
The evaluator shall verify that the TSS describes the means by which integrity of platform hardware is ensured. The TSF shall also describe how the TOE responds to failure of verification consistent with the selections in FPT_PHP_EXT.1.2.
Guidance
The evaluator shall examine the operational guidance to ensure that it describes the actions taken and notification methods used in case of failure to establish the integrity of platform hardware. If the actions are configurable, the guidance shall explain how they are configured.
Tests
?? Insert a hardware component that does not meet the integrity requirements as described in the TSS.


## FDP_TEE_EXT.1 Trusted execution environment for tenant software

### FDP_TEE_EXT.1.1 (optional/use case?)

The TSF shall implement a trusted execution environment that conforms to the following standard: [Advanced Trusted Environment: OMTP TR1 v1.1] and make this TEE available to tenant software.

TSS

Guidance

Tests






### Tenant Services

## FCS_ENT_EXT.1 Entropy for Tenant Software

### FCS_ENT_EXT.1.1 (mandatory?)

The TSF shall provide one or more mechanisms to make entropy suitable for use in FCS_RBG_EXT.1
available to tenant software.

**Application Note**
This requirement ensures that the TOE makes available sufficient entropy to any tenant
that requires it. Every entropy source need not provide high-quality entropy, but tenant
software must have a means of acquiring sufficient entropy.

A hardware noise source is a component that produces data that cannot be explained
by a deterministic rule, due to its physical nature. In other words, a hardware based
noise source generates sequences of random numbers from a physical process that
cannot be predicted. For example, a sampled ring oscillator consists of an odd number
of inverter gates chained into a loop, with an electrical pulse traveling from 
inverter to inverter around the loop. The inverters are not clocked, so the precise 
time required for a complete circuit around the loop varies slightly as various
physical effects modify the small delay time at each inverter on the line to the
next inverter. This variance results in an approximate natural frequency that 
contains drift and jitter over time. The output of the ring oscillator consists 
of the oscillating binary value sampled at a constant rate from one of the 
inverters – a rate that is significantly slower than the oscillator’s natural 
frequency.

***Evaluation Activities***

***TSS***

The evaluator shall verify that the TSS documents the entropy sources implemented by the TOE.
It is not necessary to document all the platform features that can be used by tenant software to 
contribute to entropy, rather only those features expressly provided as entropy sources. 

***Guidance***

The evaluator shall examine the AGD to ensure that it describes how to configure 
entropy sources (if applicable) and how tenant software can access the sources.

***Tests***

The evaluator shall invoke the entropy source(s) from tenant software.
The evaluator shall verify that the tenant acquires values from the 
interface.




### Core Functionality

## FPT_ROT_EXT.1 Platform Integrity Root

### FPT_ROT_EXT.1.1

The integrity of platform firmware shall be rooted in [selection:

* code or data written to immutable memory or storage,
* credentials held in immutable storage on-platform or protected storage off-platform,
* a separate management controller that is itself rooted in a mechanism that meets this requirement,
* integrity measurements held securely in an on-platform dedicated security component,
* integrity measurements held securely by an off-platform entity

].

**Application Note:** Roots of Trust are components that constitute a set of unconditionally trusted functions. The above are acceptable roots of trust for platform firmware integrity.

The ST author must select the root of trust used to ensure the integrity of the first platform firmware that executes. The integrity of subsequently executed platform firmware must be traceable back to this root or to some other root as specified in FPT_ROT_EXT.2. This SFR should be iterated for additional TOE roots (for example, a management controller or firmware executed from an add-in card).

***Evaluation Activities***
 
***TSS***

The evaluator shall verify that the TSS describes the Root of Trust on which initial integrity of platform firmware is anchored, consistent with the selection above. The description shall include means by which the Root of Trust is protected from modification.


## FPT_ROT_EXT.2 Platform Integrity Extension

### FPT_ROT_EXT.2.1

The integrity of all mutable platform firmware outside of the platform integrity root specified in FPT_ROT_EXT.1 shall be verified prior to execution or use through: [selection:

* computation and verification of a hash by trusted code/data,
* verification of a digital signature by trusted code/data,
* measurement and verification by previously trusted code/data,
* measurement and verification by an on-platform dedicated security component,
* measurement and verification by an off-platform entity
].

**Application Note:** This requirement specifies the means for extending the initial integrity of platform firmware established by FPT_ROT_EXT.1.1 to subsequently executed platform firmware and data that is located in mutable storage. (Integrity of code and data
written to immutable storage is assured).

Otherwise, integrity must be extended through cryptographic means: either through hashes or digital signatures computed and verified by firmware that is trusted because it has previously had its integrity verified or is itself a Root of Trust. Verification can be performed
by TOE components such as management controllers or non-TOE trusted entities.

### FPT_ROT_EXT.2.2

The TOE shall take the following actions if an integrity check specified in FPT_ROT_EXT.2.1 fails:

* Halt,
* Notify an administrator/user ***by [selection: generating an audit event, [assignment: notification method]]***

[**selection:** ***Stop all execution and shut down***, ***Initiate a Recovery process as specified in FPT_RVR_EXT.1***]

[**selection:**

* ***automatically***,
* ***in accordance with administrator-configurable policy***,
* ***by express determination of an administrator/user***

].

**Application Note:** Notification of an administrator can take many forms. For server-class platforms, such notification could take the form of administrator alerts or audit events. For platforms without management controllers, notification could be achieved, for example, by blinking lights, beep codes, screen indications, or local logging.

If ***generating an audit event*** is selected then FAU_GEN.1 must be included in the ST.

**Evaluation Activities**

**TSS**

The evaluator shall verify that the TSS describes the means by which initial integrity of platform firmware is extended to other platform components, and that the means are consistent with the selection(s) made in FPT_ROT_EXT.2. The TSF shall also describe how the TOE responds to failure of verification consistent with the selections in FPT_ROT_EXT.2.2.

**Guidance**

The evaluator shall examine the operational guidance to ensure that it describes the actions taken and notification methods used in case of failure to establish the integrity of the platform firmware root. If the actions are configurable, the guidance shall explain how they are configured.

**Tests**

The evaluator shall modify the platform firmware in a way that should cause a failure of the integrity check. The test passes if the mechanism specified in FPT_ROT_EXT.2.2 is triggered on the first subsequent boot of the platform. 

Depending on the protections implemented, the evaluator may need a specially crafted update module from the vendor to perform this test. 
But note that this is not necessarily the same as a test of the update mechanism. The update mechanism can be tested either at boot time or at the time of the update. This verification check must be done during boot.

If modification of platform firmware ***in situ*** or using the update mechanism is deemed to be not feasible within the time and 
cost constraints of the evaluation, then the evaluators shall make such an argument in the AAR, and with concurrence of the CC scheme, this test can be replaced by evidence of vendor testing.

## FPT_PPF_EXT.1 Protection of Platform Firmware and Critical Data

### FPT_PPF_EXT.1.1

The TSF shall allow modification of platform firmware only through the update mechanisms described in FPT_TUD_EXT.1.

**Application Note:** Platform firmware must be modifiable only through one of the secure update mechanisms specified in FPT_TUD_EXT.1. If the update mechanism itself is implemented in platform firmware, then naturally, it must itself also be modifiable only through the secure update mechanism.
Configuration data used by platform firmware that is stored in nonvolatile memory is not included in these protections.
Software portions of TSF and data critical for ensuring the integrity of the TSF are included in these protections. Specifically, this includes the key store and the signature verification algorithm used by the update mechanisms.

**Evaluation Activities**

**TSS**

The evaluator shall examine the TSS to ensure that it explains how the various areas of platform firmware and critical data are protected from modification outside of the platform firmware update mechanism described in FPT_TUD_EXT.1. If the TOE implements an authenticated secure update mechanism as specified in FPT_TUD_EXT.2, then the evaluator shall ensure that the TSS describes specifically how the signature verification code and key store is protected from update outside of the secure platform firmware update mechanism.

**Guidance**

The evaluator shall check the operational guidance to ensure that there are instructions for how to securely modify the platform firmware and critical data using a mechanism specified in FPT_TUD_EXT.1.

**Tests**

* Test 1: The evaluator shall attempt to overwrite or modify the platform firmware without invoking one of
the update mechanisms specified in FPT_TUD_EXT.1 (e.g., using a modified Linux boot loader such 
as GRUB that attempts to write to the memory where platform firmware is stored). The test succeeds
if the attempts to overwrite platform firmware fail. The evaluator shall attempt at least two 
such tests--one that attempts to overwrite the first platform firmware that executes after boot,
and one that targets the secure update mechanism (if implemented), and one that targets firmware that
has been integrity-checked since the last boot.

## FPT_RVR_EXT.1 Platform Firmware Recovery

### FPT_RVR_EXT.1.1

The TSF shall implement a mechanism for recovering from boot firmware failure consisting of

**[selection:**

* the secure local update mechanism described in FPT_TUD_EXT.4,
* installation of a known-good or recovery firmware image,
* reversion to the prior firmware image,
* installation of a recovery image that puts the TOE into a maintenance mode

**].**

**Application Note:**

This SFR must be included in the ST if:
* "Initiate a Recovery process as specified in FPT_RVR_EXT.1" is selected in FPT_ROT_EXT.2.2.
* "Initiate a Recovery process as specified in FPT_RVR_EXT.1" is selected in FPT_TUD_EXT.2.5
* The TOE implements a recovery mechanism for firmware corruption not necessarily related to integrity or update failure.

As indicated above, in addition to integrity or update failure, the TOE may use a recovery 
mechanism to deal with non-security-related failures, such as a power outage during update or a power surge during normal operation.

The recovery process may be initiated automatically on failure, as the result of Administrator/User action, or as the result of pre-configured policy. The action taken may depend on the nature of the failure as specified in FPT_ROT_EXT.2.2 and FPT_TUD_EXT.2.5.

**Evaluation Activities**

**TSS**

The evaluator shall examine the TSS section to confirm that it describes how the platform 
firmware recovery mechanism works and the conditions under which it is invoked. 

**Guidance**

The evaluator shall examine the guidance to ensure that is describes how to configure the 
conditions under which the recovery mechanism is initiated (if configurable).

**Tests**

The evaluators shall perform the following test(s):

* Test 1: To test this requirement, the evaluator shall trigger the recovery process
either by forcing an update error or a boot integrity failure and observing that 
the recovery process has been initiated.

* Test 2: The evaluator will engage with the recovery process as necessary, and after recovery
will determine the version of the current firmware image. The test is passed 
if the resultant image is as expected in accordance with policy and the selections
in FPT_RVR_EXT.1.1. If the recovery process uses the secure
local update process as specified in FPT_TUD_EXT.4, then this test is satisfied by
testing of that requirement.

## FPT_TUD_EXT.1 Trusted Update of Platform Firmware

### FPT_TUD_EXT.1.1

The TSF shall [selection:
* make no provision for platform firmware update,
* implement an platform firmware authenticated update mechanism as described in FPT_TUD_EXT.2,
* implement an platform firmware delayed-authentication update mechanism as described in FPT_TUD_EXT.3
* implement a secure local platform firmware update mechanism described in FPT_TUD_EXT.4
].

**Application Note:** The purpose of the platform firmware update mechanism is to ensure the authenticity and integrity of platform firmware updates. 

If platform firmware is immutable (not updateable by any non-destructive means) then the ST author must select "make no provision for platform firmware update." 

If platform firmware is modifiable only through a local update requiring physical presence at the platform, then the ST author must select "implement a secure local update process..." and include FPT_TUD_EXT.4 in the ST. 

If the platform implements an update mechanism that does not require physical presence at the platform, and that authenticates firmware updates prior to installing them, then the ST author selects "implement an authenticated platform update mechanism..." and include FPT_TUD_EXT.2 in the ST.

If the platform implements an update mechanism that does not require physical presence at the
platform, and that does not authenticate firmware updates prior to installing them,
then the ST author selects "implement an unauthenticated platform update mechanism..." and include FPT_TUD_EXT.3 in the ST.

**Evaluation Activities**

**TSS**

If the ST author selects "make no provision for platform firmware update," then the 
evaluator shall examine the TSS to ensure that it explains all ways of modifying platform 
firmware in the absence of any provided mechanism. For example, breaking open the case
and prying a chip off the motherboard and then reprogramming the chip. The purpose of this
activity is to ensure that the TOE does not implement a local update mechanism that does not
meet the requirements of FPT_TUD_EXT.4.

This requirement is met if the platform implements no means for updating platform firmware
and the TSS describes a method for updating or replacing platform firmware that involves
potentially destroying or damaging the TOE or some of its components.

If the ST author selects "implement platform firmware authenticated update mechanism..." then this requirement is satisfied if FPT_TUD_EXT.2 is satisfied.

If the ST author selects "implement a platform firmware delayed-authentication update mechanism..." then this requirement is satisfied if FPT_TUD_EXT.3 is satisfied.

If the ST author selects "implement a secure local platform update mechanism..." then this requirement is satisfied if FPT_TUD_EXT.4 is satisfied.

## FPT_TUD_EXT.2 Platform Firmware Authenticated Update Mechanism

### FPT_TUD_EXT.2.1

The TSF shall authenticate all platform firmware updates before installation using the digital signature algorithm specified in FCS_COP.1/Sig and the protected key store that contains [selection: the public key, hash value of the public key].

**Application Note**

The ST must include FCS_COP.1/Hash if "hash value of the public key" is selected.

### FPT_TUD_EXT.2.2

The TSF shall permit installation of platform firmware updates only if the digital signature has been
successfully verified against the key store contents as specified in FCS_COP.1/SigVer and

[selection: the version number of the platform firmware update is more recent than the version number of the current installed platform firmware, no other conditions].

**Should Rollback prevention be mandatory?**

**Application Note**
The ST author should make the selection above if the TSF supports rollback prevention. That is, the TSF does not allow "update" to an older version of the platform firmware. In general, rollback should be permitted only through a secure local update mechanism at the express direction of an Administrator/User.

### FPT_TUD_EXT.2.3

The TSF shall include a platform firmware version identifier that is accessible by the update mechanism and includes information that enables the update mechanism to determine the relative order of updates.

### FPT_TUD_EXT.2.4

The TSF shall provide an observable indication of the success or failure of the update operation.

**Application Note**
For success, this indication should include the version number of the newly installed firmware. 
For failure, see FPT_TUD_EXT.2.5.

### FPT_TUD_EXT.2.5

The TOE shall take the following actions if a platform firmware integrity, authenticity, or rollback prevention 
check fails, or a platform firmware update fails for any other reason:

* Do not install the update, 
* Notify an administrator/user by [selection: generating an audit event, [assignment: notification method]], and

[**selection:**

* ***Continue execution,***
* ***Halt***,
* ***Stop all execution and shut down***
* ***Initiate a recovery process as specified in FPT_RVR_EXT.1***

][**selection:**

* ***automatically***,
* ***in accordance with administrator-configurable policy***,
* ***by express determination of an administrator/user***

].

**Application Note:**

The platform firmware authenticated update mechanism employs digital signatures to ensure the authenticity of the firmware update image. The TSF includes a signature verification algorithm and a key store containing the public key needed to verify the signature on the firmware update image.

A hash of the public key may be stored if a copy of the public key is provided with firmware
update images. In this case, the update mechanism shall hash the public key provided with the update 
image, and ensure that it matches a hash which appears in the key store before using the provided public key to verify the signature of the update image. If the hash of the public key is selected, the ST author may iterate the FCS_COP.1/Hash requirement to specify the hashing functions used.

An indication of success or failure can be generation of an audit event by a management subsystem, a beep code, an updated version number on a splash screen, or simple failure to continue functioning.

If the update mechanism generates audit events, the ST author shall make the appropriate selections
from the audit events table

**Evaluation Activities**

**TSS**

The evaluator shall ensure that the TSS includes a comprehensive description of how the 
authentication of platform firmware updates is implemented by the TSF. The TSS should cover the 
initialization process and the activities that are performed to ensure that the
digital signature of the update image is verified before modification of the firmware.

The evaluator shall examine the TSF to ensure that it describes the platform firmware version identifier and explains its meaning and encoding.

The evaluator shall also ensure that the TSS describes the actions taken by the TSF is 
an update image fails authentication.

**Guidance**

The evaluator shall examine the operational guidance to ensure that it describes the process for 
updating the platform firmware.

The evaluator shall examine the operational guidance to ensure that it documents the observable indications of update success or failure, and that it describes how to access the platform firmware version indicators.		

**Tests**

The evaluator shall perform the following tests:

* Test 1: The evaluator determines the current version of the platform firmware, and obtains or 
produces a valid, authentic, and permissible update image of platform firmware. The evaluator 
initiates an update using this image through the process described in the operational guidance.
After the process is complete, the evaluator checks the current firmware version to ensure
that the new firmware version matches that of the update.

* Test 2: The evaluator performs the same test, this time using a valid update image that is signed
with an incorrect key. The update must fail.

* Test 3: The evaluator performs the same test, this time using an update image that is corrupted
but is signed with the correct key. The update must fail.

* Test 3: The evaluator obtains or produces an illegitimate firmware update image(s) for each of the
following cases:

* Test 4: The evaluator performs the same test, this time using a valid update image that is not signed. The update must fail.

* Test 5: If the TSF implements rollback protections, the evaluator performs the same test, this time using 				a valid, signed update image that is has an earlier version number than the currently installed						firmware. The update must fail.


## FPT_TUD_EXT.3 Platform Firmware Delayed-Authentication Update Mechanism 

### FPT_TUD_EXT.3.1

The TSF shall allow execution or use of platform firmware updates only if new platform firmware
is integrity- and authenticity-checked using the mechanism described in FPT_ROT_EXT.2 prior to its
execution or use, and

[selection: the version number of the platform firmware update is more recent than 
the version number of the previously installed platform firmware, no other conditions]

**Application Note**

This update mechanism does not require an integrity or authenticity check prior to installation, but the newly installed platform firmware must have its integrity and authenticity verified prior to 
being executed or used. In a nutshell, this update mechanism takes advantage of the existing FPT_ROT_EXT.2 requirement to avoid having to verify the integrity and authenticity of an update package.

The ST author should select "the version number of the platform firmware update is more recent than 
the version number of the previously installed platform firmware" if the TSF supports rollback prevention.

### FPT_TUD_EXT.3.2

The TSF shall include an observable platform firmware version identifier that is accessible by the
update mechanism and includes information that enables the update mechanism to determine the relative
order of updates.

### FPT_TUD_EXT.3.3

The TSF shall provide an observable indication of the success or failure of the update operation.

**Application Note**

For success, this should at least include an indication of the version number of the newly installed firmware. Notification of failure could include generation of an audit event by a management subsystem, a beep code, an updated version number on a splash screen, or simple failure to continue functioning.

### FPT_TUD_EXT.3.4

The TOE shall take the following actions if a platform firmware update integrity, authentication, or rollback-prevention check fails, or a platform firmware update fails for any other reason:

* Notify Notify an administrator/user by [selection: generating an audit event, [assignment: notification method]], and

[selection:

* Halt
* Stop all execution and shut down
* Initiate a recovery process as specified in FPT_RVR_EXT.1

]
[selection:

* automatically
* in accordance with administrator-configurable policy
* by express determination of an administrator/user

].

**Application Note**

The platform firmware unauthenticated update mechanism installs platform firmware updates without
first checking their integrity or authenticity. Instead, this mechanism either invokes a 
special authentication/integrity check on the firmware *in situ* after install or relies on the
firmware checks required by FPT_ROT_EXT.2 to ensure the integrity and authenticity of the update 
image. In either case, the integrity and authenticity of the update must be verified before the 
updated firmware is executed or used.

Likewise, if the TSF implement rollback prevention, this check must be made before the newly installed
firmware is executed.

**Evaluation Activities**

**TSS**

The evaluator shall ensure that the TSS includes a comprehensive description of how the 
authentication of platform firmware updates is implemented by the TSF. The TSS should cover the 
initialization process and the activities that are performed to ensure that the
digital signature of the update image is verified before it is executed or used.

The evaluator shall examine the TSF to ensure that it describes the platform firmware version identifier and explains its meaning and encoding.

The evaluator shall also ensure that the TSS describes the actions taken by the TSF if 
an update image fails authentication, integrity, or rollback-prevention checks.

**Guidance**

The evaluator shall examine the operational guidance to ensure that it describes the process for 
updating the platform firmware.

The evaluator shall examine the operational guidance to ensure that it documents the observable indications of update success or failure, and that it describes how to access the platform firmware version indicators.

**Tests**

Test 1: The evaluator determines the current version of the platform firmware, and obtains or 
produces a valid, authentic, and permissible update image of platform firmware. The evaluator 
initiates an update using this image through the process described in the operational guidance.
After the process is complete, the evaluator checks the current firmware version to ensure
that the new firmware version matches that of the update.

Test 2: The evaluator performs the same test, this time using a inauthentic update image. The update code must fail to execute.

Test 3: The evaluator performs the same test, this time using an update image that is corrupted
but is otherwise authentic. The update code must fail to execute.

Test 4: If the TSF implements rollback protections, the evaluator performs the same test, this time using 
a valid, signed update image that is has an earlier version number than the currently installed
firmware. The update code must fail to execute.


## FPT_TUD_EXT.4 Secure Local Platform Firmware Update Mechanism

### FPT_TUD_EXT.4.1

The TSF shall provide a secure local update mechanism that requires an assertion of physical access to the TOE
before installation of an update.

### FPT_TUD_EXT.4.2

The Administrator/User shall assert physical presence to the TSF through: [selection:

* login to the TOE from a physically connected console or terminal
* physical connection of a jumper or cable
* connection to a debug port
* [assignment: description of other mechanism for asserting physical presence] ]

**Application Note:**

This requirement pertains to platform firmware update mechanisms that do not use the 
authentication-based update mechanism described in FPT_TUD_EXT.2 or the delayed-authentication described in FPT_TUD_EXT.3. The secure local update 
mechanism ensures the authenticity and integrity of the firmware update image by requiring an Administrator/User to be physically present at the TOE. An assertion of physical presence can take the form, for example, of requiring entry of a password at a boot screen, unlocking of a physical lock (e.g., a motherboard jumper), or inserting a USB cable before permitting platform firmware to be updated. 

There is no requirement that the local update mechanism support rollback prevention.

The local update mechanism must be a designed mechanism. If update can be accomplished only
through the physical removal and replacement of a part, then there is no secure local
update mechanism. If the only way to update TOE firmware is to remove a part, then there is no firmware 
update mechanism and "make no provision for platform firmware update"
should be selected in FPT_TUD_EXT.1.1.

## FPT_TUD_EXT.4.3

The TSF shall include a platform firmware version identifier that is accessible by the update mechanism or
to the Administrator/User who asserts physical presence.

**Application Note**

For success, this indication should include the version number of the newly installed firmware. 
Notification of failure could be through a beep code, an indication on a splash screen, or simple failure to 
continue functioning.

**Evaluation Activities**

**TSS**

The evaluator shall check the TSS section to confirm that it clearly and thoroughly describes how the
secure local update functionality is implemented. 

**Guidance**

The evaluator shall review the AGD guidance and shall ensure that the instructions for using the secure local
update are clear and completely describe the actions required to complete a secure local firmware update, including how to verify the update was successful. 

**Tests**

The evaluators shall perform the following test:

* Test 1: Get a broken TOE from the other test. Use this mechanism to recover. ????

* Test 2: The evaluator next tries to update the platform firmware image without 
first asserting physical presence. The update must fail or be not possible.

## FCS_ENT_EXT.1 Entropy for Tenant Software (Optional)

### FCS_ENT_EXT.1.1

The TSF shall provide a mechanism to make platform-generated entropy available to tenant software that
meets some standard.

**Application Notes**

If this requirement is included in the ST, then there has to be an EAR.

It is expected that the tenant software making use of the entropy is privileged operating system software.

**TSS**

Something has to describe how the entropy is obtained, and how it is made available to tenant software.

**Guidance**

And the guidance has to talk about how the OS goes about getting hold of this entropy. Or entropy components?

This is really only for platforms that provide entropy specially.


### Other possible SFRs

## The TSF shall provide the ability to query the current version of the TSF software. (either programmatically, or some manner accessible to the user or administrator).

## The TSF shall provide the ability to initiate updates to TSF software.

## The TSF shall not allow update to an older version of the platform firmware except [selection:
* using the secure local update mechanism
* without express consent of the administrator/user
* unless expressly permitted by administrator-specified policy
* never
* always

## Other platform security features could be added as optional requirements:

* Other self-protections
** Physical protections?
** Covert/Side-channel mitigations?
* Security services for tenant software (things an OS can use for itself and pass along to its own tenants)
** Anti-exploitation mitigations (execution environment mitigations) (ASLR, buffer overflow protections, etc.)
** Trusted execution environment
** Provision of Entropy




----

The TOE shall take the following actions if an integrity check specified in FPT_ROT_EXT.1.1 fails:

Halt and alert or notifying and [selection:  
   Stop all execution and shut down,
   Restore the Integrity Root to a known-good state through a Recovery process as specified in FPT_RVR_EXT.1,
]

Application Note: The ability to generate audit events would generally be limited to server platforms with management controllers.


4.3.1 Detection of Corrupted Code
Execution of unauthorized or corrupted firmware on a device could damage the device, inject
malware in the system, or otherwise impact the security functions and capacities of a device or
encompassing system. The following guidelines describe mechanisms to verify the integrity of
firmware during the boot process using the Root of Trust for Detection (RTD), specified in
Section 4.1.3. While cryptographic integrity checks, either by the device itself or a host device,
are preferred, some hardware device (e.g., FPGAs or CPLDs) may use other mechanisms to
detect corruption in their code and programmable logic.
For these detection mechanisms to be effective, the design of the device needs to ensure that the
RTD remains trustworthy in the event of a successful attack on the firmware itself.
1) A successful attack which corrupts the active critical data or the firmware image, or
subverts their protection mechanisms, shall not in and of itself result in a successful
attack on the RTD or the information necessary to detect corruption of the firmware
image.
2) One or more of the following techniques shall be used by the RTD or CTD to validate
firmware code:
a) Integrity verification, using an approved digital signature algorithm or cryptographic
hash, of device firmware code prior to execution of code outside the RTD.
NIST SP 800-193 PLATFORM FIRMWARE RESILIENCY GUIDELINES
26
This publication is available free of charge from: https://doi.org/10.6028/NIST.SP.800-193
Note: Integrity verification could also be performed at runtime. These mechanisms
may or may not be anchored in the RTD.
b) Symbiont devices may rely on a host device to perform detection. If the symbiont
device boots independently from the host device, integrity verification of the
symbiont’s device firmware shall be performed prior to execution of code outside the
host CTD. In such cases, the following additional requirements apply:
i) The symbiont’s firmware shall be protected according to the requirements in
Section 4.2.1.
ii) The host device should be capable of immediately triggering a recovery of the
symbiont’s firmware, followed by a restart of the device, in cases where
corruption is detected.
c) Certain hardware devices (e.g., FPGAs, CPLDs) may have field-upgradable logic
rather than firmware code, often referred to as configuration bitstream. If these
devices do not have the ability to support cryptographic verification or the ability to
measure and report in conformance with a) or b), they shall use hardware-based
mechanisms to detect device load failures.
d) Other techniques (e.g., watchdog timers) may be used in combination with
cryptographic integrity checks to detect other problems with the initialization process
of platform devices.
3) If corruption is detected, the RTD or CTD should be capable of starting a recovery
process to restore the device firmware code back to an authentic version.
4) The detection mechanism should be capable of creating notifications of corruption.
5) The detection mechanism should be capable of logging events when corruption is
detected.
6) The detection mechanisms may be capable of using policies set by the Platform
Administrator which define the actions taken by the RTD/CTD in the above guidelines.

Secure Local Update: (from BIOS PP)
"by an authorized user" is not tested, nor does it seem to actually be required. 
Makes sense for a data center.

FPT_SLU_EXT.1 Extended: Secure Local Update
FPT_SLU_EXT.1.1 The TSF shall provide a secure local update mechanism [assignment:
description of update mechanism(s)] that requires physical access to the
TOE, by an authorized user, before permitting the system BIOS to be
updated.
FPT_SLU_EXT.1.2 The secure local update mechanism shall be used only to [selection:
replace the manufacturer's original BIOS image, recover from a corruption
of a system BIOS that cannot be fixed using the authenticated update
mechanism described in FPT_BUA_EXT.1].
Application Note:
110 This requirement identifies BIOS implementations that include a secure local update mechanism that
updates the system BIOS without using the authenticated update mechanism. The secure local update
mechanism shall ensure the authenticity and integrity of the BIOS update image by requiring a physical
presence to the TOE. Examples of secure local updates mechanism include requiring entry of an
administrator password or unlocking of a physical lock (e.g., a motherboard jumper) before permitting
the BIOS to be updated. The use of the local update mechanism is limited by the selection in
FPT_SLU_EXT.1.2.
111 The administrator guidance would include instructions for the administrator to use the local update
mechanism interface. The ST author would add the FMT_SMF.1 SFR to include a management function
to provide the administrator the ability to initiate the local update mechanism, as appropriate. 



4.3.2 Detection of Corrupted Critical Data
This section describes mechanisms to detect invalid or corrupted critical data in platform
devices. As noted above, invalid critical data could render a device inoperable or disable certain
critical security functionality. Verifying critical data is challenging, because data is often
intended to be user-configurable. The guidelines in this section recommend either directly
verifying critical data contents or implementing other mechanisms to look for symptoms of data
corruption.
1) The RTD or CTD shall perform integrity checks on the critical data prior to use. Integrity
checks may take the form, for example, of validating the data against known valid values
or verifying the hash of the data storage.
2) Either as an alternative to integrity checks (for devices that cannot support such a
capability) or in addition to those checks, the RTD or CTD may use watchdog timers to
detect potential corruption of critical data.
NIST SP 800-193 PLATFORM FIRMWARE RESILIENCY GUIDELINES
27
This publication is available free of charge from: https://doi.org/10.6028/NIST.SP.800-193
3) If corruption of critical data is detected, the RTD or CTD shall be capable of starting a
recovery process to restore the device’s critical data.
4) The detection mechanism should be capable of logging events when corruption is
detected.
5) The RTD or CTD should be capable of creating notifications of corruption.
6) The RTD or CTD may be capable of forwarding notifications of corruption.


GPCPPP:
 * Establishing Initial integrity
 * Extending Integrity to Other Components
 * Ensuring Integrity of Updates
 * Hardware Integrity
 * 3rd-Party Components

---

FPT_ROT_EXT.1.1 The integrity of platform firmware shall be rooted in [selection:

* code or data written to immutable memory or storage,
* credentials held in immutable storage or protected off-platform,
* a separate management controller that is itself rooted in a mechanism that meets this requirement,
* integrity measurements held securely in an on-platform dedicated security component,
* integrity measurements help securely by an off-platform third-party,
* a combination of the above]

App Note:
The integrity of the first platform firmware that executes must be established by one or more of the selections in FPT_ROT_EXT.1.1. 
The integrity of subsequently executed platform firmware must be traceable back to this root or to some other root. This 
SFR should be iterated for additional roots (for example, a management controller or firmware executed from an add-in card).

The integrity of subsequently executed platform firmware must be integrity-checked using a 
mechanism specified in FXX_XXX_EXT.1. 

For example, firmware written to immutable storage cannot be modified, so its integrity is ensured. The integrity of the 
immutable storage can be extended to firmware that is not written to immutable storage through cryptographic functions implemented in the 
immutable storage and using immutable credentials. 

If a platform does not have immutable storage, firmware integrity can be established through cryptographic means implemented in 
code that has had its integrity ensured by a NIST SP800-147/B-conformant update mechanism and platform protections as defined in FXX_XXX_EXT.1.  

Alternately, integrity can be established through secure storage of known-good measurements in an on-platform dedicated security component, such as a 
Trusted Platform Module (TPM), or through a trusted measurement certification process involving an off-platform third-party, such as those
defined in NIST SP 800-155..

---

Mechanisms for acceptible launch are documented in 800-155, Appendix E. (Management controller are expressly not included).

Acceptable:
- A. All platform firmware is stored in immutable storage. It cannot be modified and no updates are possible. 

- B. The initial platform firmware that executes is immutable, and it ensures the integrity of subsequent blocks of code through a mechanism defined in another requiremeent (e.g. known-value hash, cryptographic mechanism). And every block of firmware code and data is integrity checked before it runs or is used. All mutable memory and storage used for platform firmware must be modifiable only through a nonbypassable authenticated update mechanism.

- C. Initial platform firmware is integrity checked by a separate management controller before it is executed. From there we go to scenario B.

- D. All platform firmware is integrity checked by a separate management controller before it is executed.

- E. Initial platform firmware is not immutable, but is modifiable only by through the nonbypassable authenticated update mechanism. Then we go to scenario B.


FPT_FUM_EXT.1.1 The TSF shall provide an firmware update mechanism as described in FPT_FUA_EXT.1, and 
[selection: a secure local firmware update mechanism described in FPT_SLU_EXT.1, no other mechanism] to update platform firmware.

FPT_FUA_EXT.1.1 The TSF shall authenticate the source of any firmware update using the digital signature algorithm specified in FCS_COP.1/SIG using the key store that contains [selection: the public key, hash value of the public key]. 

FPT_FUA_EXT.1.2 The TSF shall allow installation of updates only if the digital signature has been successfully verified as specified in FCS_COP.1/SIG.

FPT_PBR_EXT.1.1 The TSF shall allow modification of platform firmware only through the update mechanisms described in FPT_FUM_EXT.1.

FPT_SLU_EXT.1: debug credential, physical presence
Selection should require credentials so we can require it in the high-assurance use case.





There are many ways:

- A TPM can be a part of this as a RoT for Storage or something. Nice for holding keys that are released only if measurements match.
- Storing the hash of the next block in the previous block.

Then initialize and test hardware.

Load and execute additional firmware modules—either in the system memory/storage or on hardware devices.

Execute the boot loader or whatever hands control over to the OS/tenant/workload.

Also, system management stuff like SMI handlers, ACPI, thermal management.

All code executed from system startup to handoff to workload/OS/tenant should be either a RoTPI or verified by a RoTPI, or verified by code that was verified by a RoTPI. (Should this be all code or all privileged code?)

Need a series of requirements to cover update of elements of the trust chain.


Other issues:

Authentication, authorization

Rollback protections

Automatic recovery? Manual recovery?

Threats to the boot firmware/platform:

- Supply chain
- User-installation of malicious update
- Compromise of system to install malicious software by malicious tenant software
- Network-based compromise
- Rollback to a vulnerable version of firmware

Need a process for verifying the authenticity and integrity of platform firmware, and

A mechanism for ensuring that platform firmware cannot be modified outside of the secure update process.

The RTU and the BIOS (excluding configuration data used by the BIOS that is stored in nonvolatile memory) shall be protected from unintended or malicious modification using a mechanism that cannot be overridden outside of an authenticated BIOS update.

The protection mechanism shall be protected from unauthorized modification.

The authenticated BIOS update mechanism shall be protected from unintended or malicious modification by a mechanism that is at least as strong as that protecting the RTU and the system BIOS.

The protection mechanism shall protect relevant regions of the system flash memory containing the system BIOS prior to executing firmware or software that can be modified without using an authenticated update mechanism or a secure local update mechanism.

Protections should be enforced by hardware mechanisms that are not alterable except by an authorized mechanism.




# Use Cases

### End-User Devices

Thin/Zero Clients (physical)

Laptops, tablets

High-Assurance

Desktops

High-Assurance

Mobile Device

Normal

High-Assurance Mobile Device

Server-Class Hardware

Data Center-based

Field-based (Edge servers)

Staffed

Unmanned

IoT Hosting

IoT

Infrastructure

Network Device

#

# Threats

## Physical Protection

**T.PHYSICAL (some use cases)**

An attacker with physical access might be able to compromise TOE integrity, subvert TOE protections, or access tenant data through hardware attacks such as probing, physical manipulation, fault-injection, side-channel analysis, environmental stress, or activating disabled features or pre-delivery services. (This threat is not included in all use cases).

**O.** **PHYSICAL\_INTEGRITY (some use cases)**

Protect the physical platform and interfaces from access by physical means such as probing, physical manipulation, fault-injection, side-channel analysis, environmental stress, or activating disabled features or pre-delivery services. This includes specification of:

- Requirements for tamper detection
- Requirements for disabling or protection of external debug interfaces
- Requirements for updateability
- Requirements for environmental shielding

**O.ATTACK\_DETECTION\_AND\_RESPONSE (some use cases)**

Detected attempts to compromise the physical or logical integrity of the TOE must be indicated to a user or reported to an enterprise security authority. This includes specification of:

- Requirements for responses to particular detected events. (resilience, secure state, etc.)
- Requirements for basic auditing capabilities and protection of audit records.
- Requirements for secure transmission of audit records (if applicable)

**T.SIDE\_CHANNEL\_LEAKAGE**

An attacker running in a tenant context might be able to leverage physical effects caused by the operation of the TOE to derive sensitive information about other tenants or the TOE. (e.g., row-hammer, processor predictive execution flaws).

**O.MITIGATE\_FUNDAMENTAL\_FLAWS.**

The TOE must have a capability for mitigating or fixing fundamental flaws through update or some other technical or operational means. This includes specifications of:

- Requirements for updateabililty of TOE firmware.

**T.PERSISTENCE**

An attacker might be able to establish a permanent presence on the TOE in firmware. This could result in permanent compromise of tenant information, as well as TOE updates and functionality. This threat does not encompass attacker presence in tenant software, as tenant software is not part of the TOE.

**O.PROTECTED\_FIRMWARE**

TOE firmware can be modified only through a non-bypassable trusted update process. This ensures the integrity of firmware both during the update process and while at rest. This includes specification of:

- Requirements for invocation of the trusted update process
- Requirements for non-bypassability of the update process
- Requirements for detection and reporting of attempts to modify TOE firmware outside of the trusted update process.

**T.UPDATE\_COMPROMISE**

An attacker might attempt to supply a compromised firmware update to the TOE firmware update process. Such updates can undermine the security functionality of the device if they are unauthorized, unauthenticated, or are improperly validated using non-secure or weak cryptography.

**O.UPDATE\_INTEGRITY**

Updates to TOE firmware must be authorized, authenticated, and properly validated prior to installation. This includes specification of:

- Requirements for protection of updates
- Requirements for authentication of update packages
- Requirements for management of updates
- Requirements for detection and reporting of update events, whether authorized or not.

**O.STRONG\_CRYPTOGRAPHY**

Cryptography must meet the standards required for protection of National Security Systems data (in accordance with CNSSP 15, &quot;Use of Public Standards for Secure Information Sharing&quot;). This includes specification of:

- Requirements for use and configuration of cryptographic operations.
- Requirements for key generation.
- Requirements for random bit generation support.

**T.SECURITY\_FUNCTIONALITY\_FAILURE**

An attacker could leverage failed or compromised security functionality to access, change, or modify tenant data, TOE data, or other security functionality of the device.

**O.SECURITY\_FUNCTIONALITY\_INTEGRITY**

The TOE should be able not be able to operate with failed or degraded security functionality in such a way as might compromise the security or integrity of the TOE or of TOE data (or tenant data)?.

- Requirements for detection of degraded or failed security functionality.
- Requirements for protection of platform credentials against compromise (secret keys, passwords, etc.)
- Requirements for secure destruction of platform credentials (if applicable)
- Requirements for quality of credentials (password lengths and the like)

**T.TENANT-BASED\_ATTACK**

An attacker running software as a tenant can attempt to access or modify TOE firmware or functionality. Note that direct tenant attacks against other tenants are not encompassed by this threat as they out of scope.

**O.TENANT\_SECURITY**

The TOE should provide capabilities and security services to tenant software to help tenants help themselves. This includes specification of:

- Requirements for providing cryptographic support to tenants (random bit generation, crypto support instructions).
- Requirements for support for separation of tenant workloads (multi-user use case?)
- Requirements for supporting secure storage of tenant credentials (??).
- Requirements for supporting secure boot of a tenant operating system.

**T.NETWORK-BASED\_ATTACK**

An attacker from off the TOE can attempt to compromise the TOE through a network interface connected to an active TOE component, such as a management subsystem.

**O.TRUSTED\_CHANNELS**

Certain types of network communications with the TOE must be protected with guaranteed confidentiality, integrity, and authenticity. Such traffic includes communications with remote administrators, audit servers, update servers, and credential managers. This objective includes specification of:

- Requirements for the use of secure network protocols
- Requirements for the use of public key certificates
- Requirements for the authentication of endpoints

**T.UNAUTHORIZED\_RECONFIGURATION**

An attacker might be able to modify the configuration of the TOE and alter its functionality. This might include, activating dormant subsystems, disabling hardware assists, or altering boot-time behaviors.

O.CONFIGURATION\_INTEGRITY

The TOE should detect or prevent unauthorized users from being able to modify the system configuration. This includes:

- Requirements for authentication of Administrators before application of configuration modifications.
- Requirements for detection and reporting of attempts to modify the TOE configuration.

**T.UNAUTHORIZED\_PLATFORM\_ADMINISTRATOR**

An attacker might be able to attain platform administrator status by defeating or bypassing authentication measures.

**O.AUTHORIZED\_ADMINISTRATOR**

The TOE must ensure that Administrative actions can be taken only by authorized Administrators. This includes specification of:

- Requirements specifying actions allowable for the Administrator role
- Requirements for processes for authenticating Administrators
- Requirements for protection of Administrator credentials
- Requirements for setup and operation of a secure channel for remote administration
- Requirements for management of administrator sessions.

# Assumptions

**A.PHYSICAL\_PROTECTION** (some use cases)

The TOE is assumed to be physically protected in its operational environment and thus is not subject to physical attacks that could compromise its security or its ability to support the security of tenant workloads.

**A.ROT\_INTEGRITY**

The TOE includes one or more Roots of Trust composed of TOE firmware, hardware, and pre-installed credentials. Roots of Trust are assumed to be free of malicious capabilities as their integrity cannot be verified.

**A.TRUSTED\_ADMINISTRATOR (is this for all use cases?)**

TOE Security Administrator are assumed to be trusted and to act in the best interest of security for the organization. The TOE is not expected to be capable of defending against a malicious Administrator that actively works to bypass or compromise the security of the platform.

**A.MFR\_ROT**

The root signing credential of the manufacturer is assumed to be secure and has not been compromised.

**A.TRUSTED\_DEVELOPMENT\_AND\_BUILD\_PROCESSES**

The TOE cannot protect itself during its own development and build processes. Therefore it is assumed that the developers and participants in the build process are not hostile. (Are we assuming that the processes are free of error? I think not.)

**A.SUPPLY\_CHAIN\_SECURITY**

The hardware components that comprise the TOE are assumed to be non-hostile and not compromised at the time of TOE construction. Likewise, the TOE is assumed to retain its integrity throughout transportation until delivery to its operational site.

**A.CORRECT\_INITIAL\_CONFIGURATION**

It is assumed that the initial setup and configuration of the TOE at its operational site is correct and in accordance with organizational security policy and operational use case.

**A.UNTRUSTED\_TENANT\_SOFTWARE**

Tenant software is assumed to be hostile.

**A.TRUSTED\_USERS**

Physically present non-administrative users of the TOE are assumed to be trusted as far as they are assumed to not be actively trying to subvert the system. (Not for all use cases).

**A.REGULAR\_UPDATES**

It is assumed that the manufacturer provides updates to TOE firmware in a timely manner in response to known vulnerabilities, and that Administrators apply these updates when they are received.

## Security Objectives for the Operational Environment

**OE.PHYSICAL (not all use cases)**

Physical security commensurate with the value of the TOE and the data it contains is provided by the environment.

OE.TRUSTED\_ADMIN

OE.UPDATES

# Security Functional Requirements &amp; Notes


# SFRs from other places:

## Mobile Device Fundamentals 3.1

[FCS\_STG\_EXT.1.1](about:blank#FCS_STG_EXT.1.1): The [TSF](about:blank#abbr_TSF) shall provide [**selection** : _mutable hardware_, _software-based_] secure key storage for asymmetric private keys and [**selection** : _symmetric keys_, _persistent secrets_, _no other keys_].

[FCS\_STG\_EXT.1.3](about:blank#FCS_STG_EXT.1.3): The [TSF](about:blank#abbr_TSF) shall be capable of destroying keys/secrets in the secure key storage upon request of [**selection** : _the user_, _the administrator_].

[FDP\_STG\_EXT.1.1](about:blank#FDP_STG_EXT.1.1): The [TSF](about:blank#abbr_TSF) shall provide protected storage for the Trust Anchor Database.

FPT\_AEX\_EXT.4.2: The TSF shall enforce isolation of address space between applications.

[FPT\_JTA\_EXT.1.1](about:blank#FPT_JTA_EXT.1.1): The [TSF](about:blank#abbr_TSF) shall [**selection** : _disable access through hardware_, _control access by a signing key_] to JTAG.

[FPT\_TST\_EXT.1.1](about:blank#FPT_TST_EXT.1.1): The [TSF](about:blank#abbr_TSF) shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of all cryptographic functionality.

FPT\_TST\_EXT.2(1): The [TSF](about:blank#abbr_TSF) shall verify the integrity of the bootchain up through the Application Processor OS kernel stored in mutable media prior to its execution through the use of [**selection** : _a digital signature using an immutable hardware asymmetric key_, _an immutable hardware hash of an asymmetric key_, _an immutable hardware hash_, _a digital signature using a hardware-protected asymmetric key_].

FPT\_TUD\_EXT.2.1: The [TSF](about:blank#abbr_TSF) shall verify software updates to the Application Processor system software and [**selection** : _[ __**assignment**__ : __other processor system software] _, _no other processor system software_] using a digital signature verified by the manufacturer trusted key prior to installing those updates.

FPT\_TUD\_EXT.2.2: The [TSF](about:blank#abbr_TSF) shall [**selection** : _never update_, _update only by verified software_] the [TSF](about:blank#abbr_TSF) boot integrity [**selection** : _key_, _hash_].

FPT\_TUD\_EXT.2.3: The [TSF](about:blank#abbr_TSF) shall verify that the digital signature verification key used for [TSF](about:blank#abbr_TSF) updates [**selection** : _is validated to a public key in the Trust Anchor Database_, _matches an immutable hardware public key_].

FPT\_TST\_EXT.3 (sel-based): The [TSF](about:blank#abbr_TSF) shall not execute code if the code signing certificate is deemed invalid.

FPT\_TUD\_EXT.3 (sel-based): The [TSF](about:blank#abbr_TSF) shall not install code if the code signing certificate is deemed invalid.

FPT\_BBD\_EXT.1 (obj): The [TSF](about:blank#abbr_TSF) shall prevent code executing on any baseband processor (BP) from accessing application processor (AP) resources except when mediated by the AP.

FPT\_TST\_EXT.2(2) (obj): The [TSF](about:blank#abbr_TSF) shall verify the integrity of [**selection** : _all executable code stored in mutable media_, _[ __**assignment**__ : __list of other executable code] _], stored in mutable media prior to its execution through the use of [**selection** : _a digital signature using an immutable hardware asymmetric key_, _an immutable hardware hash of an asymmetric key_, _an immutable hardware hash_, _a digital signature using a hardware-protected asymmetric key_, _hardware-protected hash_].

FPT\_TUD\_EXT.4.2 (obj): The [TSF](about:blank#abbr_TSF) shall verify that software updates to the [TSF](about:blank#abbr_TSF) are a current or later version than the current version of the [TSF](about:blank#abbr_TSF).

## Network Device cPP:

FPT\_TUD\_EXT.1.1: The TSF shall provide Security Administrators the ability to query the currently executing version of the TOE firmware/software and [selection: the most recently installed version of the TOE firmware/software; no other TOE firmware/software version].

FPT\_TUD\_EXT.1.2: The TSF shall provide Security Administrators the ability to manually initiate updates to TOE firmware/software and [selection: support automatic checking for updates, support automatic updates, no other update mechanism]. FPT\_TUD\_EXT.1.2

FPT\_TUD\_EXT.1.3: The TSF shall provide means to authenticate firmware/software updates to the TOE using a [selection: X.509 certificate, digital signature, published hash] prior to installing those updates.

FPT\_TUD\_EXT.2.1 The TSF shall check the validity of the code signing certificate before installing each update.

FPT\_TUD\_EXT.2.2 If revocation information is not available for a certificate in the trust chain that is not a trusted certificate designated as a trust anchor, the TSF shall [selection: not install the update, allow the Administrator to choose whether to accept the certificate in these cases].

FPT\_TUD\_EXT.2.3 If the certificate is deemed invalid because the certificate has expired, the TSF shall [selection: allow the Administrator to choose whether to install the update in these cases, not accept the certificate].

FPT\_TUD\_EXT.2.4 If the certificate is deemed invalid for reasons other than expiration or revocation information being unavailable, the TSF shall not install the update.

## Dedicated Security Component cPP:

FDP\_MFW\_EXT.1.1 The TSF shall be maintained as [selection: immutable, mutable] firmware.

FPT\_MOD\_EXT.1.1 The TSF shall provide no access to debug modes.

FPT\_PHP.3.1 The TSF shall resist [data extraction via fault injection, extreme temperatures, abnormal voltage] to the [TSF storage elements that contain [selection: SDEs, SDOs, firmware]] by responding automatically such that the SFRs are always enforced.

FPT\_PRO\_EXT.1.2 The TSF shall maintain Root of Trust data as [selection: immutable, mutable if and only if its mutability is controlled by a unique identifiable owner].

FPT\_ROT\_EXT.1.1 The TSF shall provide a Root of Trust for Storage, a Root of Trust for Authorization, and [selection: Root of Trust for Measurement, Root of Trust for Reporting, no others].

FPT\_ROT\_EXT.2.1 The TSF shall prevent unauthorized access to SDOs associated with the Root of Trust for Storage.

FPT\_TST.1.1 The TSF shall run a suite of self tests during power-on start-up, [selection: periodically during normal operation, at the request of the authorized user, at no other condition, at the conditions [assignment: conditions under which self test should occur]] to demonstrate the correct operation of [the TSF].

FPT\_TST.1.2 The TSF shall provide authorized users with the capability to verify the integrity of [TSF data].

FPT\_TST.1.3 The TSF shall provide authorized users with the capability to verify the integrity of the [TSF].

FCS\_ENT\_EXT.1.1 The TSF shall provide an interface to make entropy that meets FCS\_RBG\_EXT.1 available to external IT entities.

FPT\_ROT\_EXT.3.1 The TSF shall be able to attest to a state as represented by platform characteristics with a Root of Trust for Reporting mechanism that uses for its identity [selection: a cryptographically verifiable identity in FPT\_PRO\_EXT.1, an alias key bound to the cryptographically verifiable identity in FPT\_PRO\_EXT.1] and using a signature algorithm as specified in FCS\_COP.1/SigGen.

FDP\_FRS\_EXT.2.1 Upon initiation of a factory reset, the TSF shall destroy [all non-persistent SDOs] and restore the following pre-installed SDOs to their factory settings: [assignment: preinstalled SDOs to be restored during a factory reset].

FDP\_MFW\_EXT.2.1 The TSF shall have the ability to verify the integrity of the firmware.

FDP\_MFW\_EXT.2.2 The TSF shall provide a capability to generate evidence of the integrity of the firmware.

FDP\_MFW\_EXT.3.1 The TSF shall have the ability to verify the authenticity of the firmware.

FDP\_MFW\_EXT.3.2 The TSF shall provide a capability to generate evidence of the authenticity of the firmware.

FPT\_FLS.1.1/FW The TSF shall preserve a secure state when the following types of firmware failures occur: [authenticity violation, integrity violation, rollback violation].

FPT\_RPL.1.2/Rollback The TSF shall prevent the execution of the loaded firmware and perform [selection, choose one of: [assignment: other actions], no other actions] when replay is detected.
