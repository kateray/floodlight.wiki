**Title:** Information Escrows

**Publication Date:** 2012

**Authors:** Ian Ayres

**Links:** [Full Paper](http://digitalcommons.law.yale.edu/cgi/viewcontent.cgi?article=5773&context=fss_papers)

* _Information Escrow_ - allows people to transmit sensitive information to a trusted third party who only forwards under specified circumstances
* _first-mover disadvantage_ - many risks to being the first one to report, especially if you don't know if there are others

### Information Escrows in Action
* try to eliminate discretion of agent. Escrow agents need to be **trusted**, but their function tends to be largely **ministerial**
* _Commitment Escrows_ - depositor puts damaging/embarrassing information into lockbox that will be released if depositor fails to meet commitment. E.g. addition, weight loss, criminal database
* _Posthumous disclosure_ - preserve information and make sure that release is not disrupted by death or changed preferences. Wills, for example.
* _Shared Interest Escrow_ - settlement escrows in which both parties express interest in settling dispute by depositing offers
   * Chatterjee & Samuelson mechanism - buyer & seller announce prices and if buyer's bid is higher, escrow agent announces trade at mean price. Proved to be the most efficient mechanism. However, they only have one shot at negotiation.
   * dating escrows, only match if both people are interested
   * mutual consent registry - initial contact between adopted children & biological parents. Exists in 30 states.

### Allegation Escrows for sexual harassment reporting
* Unlike shared interest, depositor doesn't know identity of person with whom she is trying to discover shared interest. Her fear isn't response from other depositors, but retaliation from non-depositors
* Benefits
  * mitigates first-mover disadvantage because she won't bear the brunt of reaction. There is safety in numbers
  * Sometimes they are not sure that what they experienced was harassment. Eliminates "wrongdoing uncertainty"
  * the possibility that different victims independently allege details enhances the credibility of each, due to both copycat & priming effects
  * Could increase quantity and quality of claims by providing straightforward venue (if well-designed)
  * Can provide higher quality of evidence, similar to telling a friend but with less possibility of bias
* Concerns
  * allegation escrows could reduce the sheer quantity of actionable complaints
  * Creates an uneven playing field, the accuser has all evidence recorded but accused has to rely on memories
  * Bad-faith depositors uploading fabricated complaints to discover others
  * Collusion among bad faith complainants could be harder to detect
  * So there is the possibility that this could increase Type II errors (false accused). However, if we are starting from the assumption that Type I errors (underreporting) are the main problem, this could be justified

### Implementation
* Title IX of Education Amendment of 1972 - prohibits gender-based discrimination in public schools
  * schools are required to investigate when they should reasonably know - so would escrowed allegations count as "reasonably should know"?
  * they are also supposed to investigate without regard to confidentiality, which may make some people not want to use
* Title VII of Civil Rights Act - sort of equivalent to Title IX for employers, but with an even more active role
  * companies can avoid damages if they show they offered reasonable options that the employee didn't take
  * They may not want systems that don't notify them
* **Any escrow system should be clearly and legally distinct from the company it serves** because they shouldn't have access to the info
* Escrow service should avoid any implication that it has an obligation to forward complaints
* Orgs could also misuse the information, like discovering unrelated illegal activity
* Recommended that escrow service has discretion about forwarding, to prevent fraud
* Explicitly declaim responsibility

### Duties of the service:
1. Preserve the deposit
2. Keep the deposit confidential
3. Inquire whether deposit matches others
4. If release triggered, forward to pre-specified recipients

### Potential Models / Features that can be adjusted
* _Tailoring the Disclosure Recipient_ - the service could just reveal the depositors' identities to each other. This could increase the number of deposits, but also number of fallacious deposits seeking to uncover identity
* _Tailoring the trigger_ - depositors could choose the trigger. But this could be complicated to message
* _Tailoring depositor acceleration and withdrawal rights_ - Should specify if you can rescind or accelerate
  * Recommend acceleration because it could lead to more complaints
  * Maybe depositors would get notified of statue of limitations
  * Don't recommend withdrawal because we would be deprived of the deterrence value of complaints. Also worry that rescindable complaints would be taken less seriously. Maybe bad actors would do a short-term deposit just to see what it triggers
* _Tailoring Interim Disclosures_ - you could warn someone that there were allegations against them, without saying who.
  * Downside is that it might trigger retaliation against victims
  * Perhaps aggregate info could be shared with public, to help alert of systemic issues
  * However you don't want to make the disclosure rules too complicated
* _Managing salience_ - the worst outcome is many orphaned submissions
  * Maximizing the number of users is critical
  * Escrow developers need to overcome a lack of faith in the system:
    * **Hassle/emotional strain**
    * **User-perceived inertia**
  * Consider narrowly-targeted rollout model
* _Matching Algorithm_ - group-based matching, where allegations are against a group rather than individual
  * allegations of different degrees shouldn't be matched
  * screener must decide whether to err on underreporting or overreporting

### Other Applications
* _Whistleblowing_ - anti-retaliation protections not always sufficient
  * E.g. ADES (adverse-drug events), usually underreported by patients and doctors
* _Suspicion Escrows_ - friends report a suspicion of adultery that is only forwarded if enough claims
* _Insecurity Escrows_ - way to receive negative feedback, perhaps anonymously or only a subset