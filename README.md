# Endpoint Security Minimum Data Standards Technical Guide

## Overview

In support of the Department of Defense (DoD) Chief Information Officer (CIO) and United States Cyber Command, DISA Program Executive Office (PEO) Cyber has developed the Endpoint Security Minimum Data Standards Technical Guide and associated artifacts. The resources extend guidance provided in Tab B to the DoD Chief Information Security Officer memorandum, “Endpoint Security Minimum Data Standards and Endpoint Security Criteria,” released on 9 July 2023. The primary objective of these resources is to ensure that critical endpoint, device, and compliance data can be consistently represented, cross-referenced, and exchanged, enabling robust asset management and compliance tracking within complex enterprise environments. Version 1.1 expands the original technical guidance to address Comply-to-Connect (C2C) and Operational Technology (OT)/Control Systems (CS), supported by XML encoding examples and companion artifacts.

**Endpoint Security Minimum Data Standards Technical Guide (v1.1)** includes the following resources:

- **Master Device Endpoint Record (MDER) Metadata Name Assignment and Formatting worksheet:** Catalogs over 700 unique data elements across seven primary categories—including network, hardware, software, operational context, user data, security products, and vulnerability/compliance information. The worksheet specifies the data labels and their intended mappings to the Tab B described data requirements.

- **Comply-to-Connect (C2C) Annex:** Provides a data dictionary specifically designed to guide data reporting by C2C implementations and vendors, with alignment to the MDER.

- **Operational Technology/Control Systems (OT/CS) Annex:** Extends the MDER to establish a minimum common set of OT/CS data elements supporting device identification, asset management, and understanding of device security posture.

- **MDER XML-Based Asset Inventory Samples:** Four sample worksheets demonstrating the data constructs described in the MDER. These worksheets contain representative device, configuration, compliance, and vulnerability data using the DoD Assessment Results Format (ARF) XML structure.

- **C2C XML Sample:** Demonstrates the encoding of C2C-specific data elements.

- **OT/CS XML Sample:** Demonstrates the encoding of data constructs defined in the OT/CS Annex.

The XML examples are designed to demonstrate how diverse cybersecurity data types, ranging from device hardware and software inventory to patch status and open ports, can be encoded into ARF documents that will successfully process into the existing Continuous Monitoring and Risk Scoring (CMRS) system.

## Companion Artifacts

The following artifacts complement the Endpoint Security Minimum Data Standards Technical Guide v1.1 and provide additional guidance for implementation, integration, and cybersecurity situational awareness.

### Comply-to-Connect (C2C)

- **C2C Data Tagging Integration Guide:** Documents the XML tagging conventions required to support CMRS data ingestion, parsing, and mapping for C2C Steps 3 and 4. This guide complements the C2C Annex incorporated into v1.1 of the Technical Guide.

### Operational Technology/Control Systems (OT/CS)

- **OT/CS Concept of Operations (CONOPS):** Defines a vendor-agnostic approach for OT/CS discovery, analysis, and reporting, supporting consistent implementation and cybersecurity situational awareness across OT/CS environments.

- **OT/CS Situational Awareness Binning Matrix:** Provides a framework for categorizing sensor types, data feeds, analytics, repositories, and visualization capabilities in support of OT/CS cybersecurity situational awareness.

## Endpoint Security Minimum Data Standards Technical Guide Version History

### Version 1.1

- Incorporated the C2C Annex and associated XML implementation sample.
- Incorporated the OT/CS Annex and associated XML implementation sample.
- Expanded technical guidance to support C2C and OT/CS data representation and reporting.

### Version 1.0

- Initial release of the Endpoint Security Minimum Data Standards Technical Guide.
- Established the MDER Metadata Name Assignment and Formatting worksheet.
- Provided representative ARF XML-based asset inventory samples to support data standardization and CMRS integration.


