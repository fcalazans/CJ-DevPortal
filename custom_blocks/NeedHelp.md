---
name: NeedHelp
---
import React from 'react';

export const NeedHelp = ({ ticketUrl = "/docs/submit-a-support-ticket" }) => (
  <>
        <div className="nh-card">
      <p className="nh-text">Need help? Contact your CJ Integration Engineer for account-specific support.</p>
      <a className="nh-btn" href={ticketUrl}>Submit a support ticket →</a>
    </div>
  </>
);

<NeedHelp />
