---
name: GetTestLink
---
export const GetTestLink = () => (
  <div style={{ fontFamily: "'IBM Plex Sans', sans-serif", padding: "0 0 2rem" }}>

    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&family=DM+Mono:wght@400;500&display=swap');

      .gtl-wrap {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 12px;
        padding: 20px 24px;
      }
      .gtl-label {
        font-size: 11px;
        font-weight: 600;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: #94a3b8;
        margin-bottom: 18px;
      }
      .gtl-grid {
        display: grid;
        grid-template-columns: 1fr 24px 1fr 24px 1fr 24px 1fr;
        grid-template-rows: auto auto;
        row-gap: 20px;
      }
      .gtl-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        gap: 8px;
      }
      .gtl-num {
        width: 28px;
        height: 28px;
        border-radius: 50%;
        background: #025450;
        color: #fff;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        font-weight: 600;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
      }
      .gtl-text {
        font-size: 11px;
        color: #475569;
        line-height: 1.4;
      }
      .gtl-arrow {
        display: flex;
        align-items: flex-start;
        justify-content: center;
        padding-top: 7px;
        color: #cbd5e1;
        font-size: 16px;
      }
      .gtl-breadcrumb {
        display: inline-flex;
        align-items: center;
        gap: 3px;
        margin-top: 2px;
        font-family: 'IBM Plex Mono', monospace;
        font-size: 10px;
        font-weight: 500;
        color: #025450;
        background: #e8f4f3;
        border: 1px solid #b2d8d6;
        padding: 2px 7px;
        border-radius: 4px;
        white-space: nowrap;
      }
      .gtl-note {
        margin-top: 16px;
        padding-top: 14px;
        border-top: 1px solid #e2e8f0;
        font-size: 11px;
        color: #94a3b8;
        display: flex;
        align-items: center;
        gap: 6px;
      }
      .gtl-note code {
        font-family: 'IBM Plex Mono', monospace;
        font-size: 11px;
        background: #e8f4f3;
        color: #025450;
        padding: 1px 5px;
        border-radius: 3px;
        border: 1px solid #b2d8d6;
      }
    `}</style>

    <div className="gtl-wrap">
      <div className="gtl-label">How to get a CJ test link</div>

      <div className="gtl-grid">

        {/* Row 1 */}
        <div className="gtl-step">
          <div className="gtl-num">01</div>
          <div className="gtl-text">Log into<br />CJ Account Manager</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">02</div>
          <div className="gtl-text">Navigate to Tag Testing</div>
          <span className="gtl-breadcrumb">Account › Tag Testing</span>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">03</div>
          <div className="gtl-text">Use existing link<br />or Create Test Link</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">04</div>
          <div className="gtl-text">Name the<br />test link</div>
        </div>

        {/* Row 2 */}
        <div className="gtl-step">
          <div className="gtl-num">05</div>
          <div className="gtl-text">Enter destination URL<br />(must be https://)</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">06</div>
          <div className="gtl-text">Hit<br />Save</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">07</div>
          <div className="gtl-text">Click Place Test Order<br />to generate a link</div>
        </div>

        {/* Empty cells to fill row 2 */}
        <div />
        <div />

      </div>

      <div className="gtl-note">
        ↻ Each click on Place Test Order generates a new window with a unique <code>cjevent</code> appended to your URL.
      </div>
    </div>

  </div>
);

<GetTestLink />
